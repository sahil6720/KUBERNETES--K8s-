
```bash

#!/usr/bin/env bash
set -Eeuo pipefail

K8S_VERSION="v1.29"
CONTAINERD_CONFIG="/etc/containerd/config.toml"

if [[ "${EUID}" -eq 0 ]]; then
  SUDO=""
else
  SUDO="sudo"
fi

if ! grep -qi ubuntu /etc/os-release; then
  echo "This script is intended for Ubuntu." >&2
  exit 1
fi

echo "Disabling swap for this session..."
$SUDO swapoff -a

echo "Configuring kernel modules..."
$SUDO tee /etc/modules-load.d/k8s.conf >/dev/null <<'EOF'
overlay
br_netfilter
EOF

$SUDO modprobe overlay
$SUDO modprobe br_netfilter

echo "Configuring networking sysctl settings..."
$SUDO tee /etc/sysctl.d/k8s.conf >/dev/null <<'EOF'
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

$SUDO sysctl --system

echo "Installing containerd..."
$SUDO apt-get update
$SUDO apt-get install -y ca-certificates curl

$SUDO install -m 0755 -d /etc/apt/keyrings
$SUDO curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc
$SUDO chmod a+r /etc/apt/keyrings/docker.asc

ARCH="$(dpkg --print-architecture)"
. /etc/os-release

echo "deb [arch=${ARCH} signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu ${VERSION_CODENAME} stable" \
  | $SUDO tee /etc/apt/sources.list.d/docker.list >/dev/null

$SUDO apt-get update
$SUDO apt-get install -y containerd.io

echo "Configuring containerd to use systemd cgroups..."
$SUDO mkdir -p /etc/containerd
containerd config default | $SUDO tee "$CONTAINERD_CONFIG" >/dev/null

$SUDO sed -i \
  -e 's/SystemdCgroup = false/SystemdCgroup = true/' \
  -e 's#sandbox_image = "registry.k8s.io/pause:[^"]*"#sandbox_image = "registry.k8s.io/pause:3.9"#' \
  "$CONTAINERD_CONFIG"

$SUDO systemctl enable --now containerd
$SUDO systemctl restart containerd

echo "Installing Kubernetes ${K8S_VERSION} components..."
$SUDO apt-get install -y apt-transport-https ca-certificates curl gpg
$SUDO install -m 0755 -d /etc/apt/keyrings

curl -fsSL "https://pkgs.k8s.io/core:/stable:/${K8S_VERSION}/deb/Release.key" \
  | $SUDO gpg --dearmor --yes -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
$SUDO chmod 0644 /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/${K8S_VERSION}/deb/ /" \
  | $SUDO tee /etc/apt/sources.list.d/kubernetes.list >/dev/null

$SUDO apt-get update
$SUDO apt-get install -y kubelet kubeadm kubectl
$SUDO apt-mark hold kubelet kubeadm kubectl

echo
echo "Installation complete."
echo "Kernel modules:"
lsmod | grep -E '^(overlay|br_netfilter)' || true
echo
echo "Containerd status:"
$SUDO systemctl --no-pager --full status containerd || true
echo
echo "Note: swap is disabled for this session. To keep it disabled after reboot,"
echo "disable or comment out the swap entry in /etc/fstab."

```
