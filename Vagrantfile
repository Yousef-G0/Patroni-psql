Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/jammy64"
  config.vm.box_check_update = false

  nodes = [
    { name: "pg-master",   ip: "192.168.56.10" },
    { name: "pg-replica1", ip: "192.168.56.11" },
    { name: "pg-replica2", ip: "192.168.56.12" },
    { name: "haproxy",     ip: "192.168.56.20" },
  ]

  nodes.each do |node|
    config.vm.define node[:name] do |n|
      n.vm.hostname = node[:name]
      n.vm.network "private_network", ip: node[:ip]

      n.vm.provider "virtualbox" do |vb|
        vb.name   = node[:name]
        vb.cpus   = 1
        vb.memory = node[:name] == "haproxy" ? 512 : 1024
      end

      n.vm.provision "shell", path: "bootstrap.sh"
    end
  end
end
