Vagrant.configure("2") do |config|
  config.vm.define "ubun20" do |node|
    node.vm.box = "generic/ubuntu2004"
    node.vm.hostname = "ubun20"
    node.vm.network "private_network", ip: "172.17.29.60"
    node.vm.provider "parallels" do |prl|
      prl.memory = "2048"
      prl.cpus = 2
      prl.guest = "ubuntu"
      prl.arch = "arm64"
    end
  end
end

