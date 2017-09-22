2017 was very challenging for us:
* We fully refactored [000webhost.com](https://www.hostinger.com/blog/engineering/awex-ipv6/) project;
* Started [automating](https://www.hostinger.com/blog/engineering/the-cost-of-infrastructure-automation/) almost everything what's possible to avoid manual work.

As we wrote in previous posts we use Chef and [Ansible](https://www.hostinger.com/blog/engineering/ansible-hostinger) for most of the tasks. 

The last few months we are shipping an enormous amount of new servers due to huge demand for [premium shared hosting](https://www.hostinger.com/). 

Before that we had this process done manually which means creating hardware RAIDs, setting IP addresses, installing OS, etc. Fortunatelly we decided to stop here and put this process to be fully automated as well. We employed [PXE](https://en.wikipedia.org/wiki/Preboot_Execution_Environment) for this kind of job. 

#### Why PXE?

It allows us to fully converge our infrastructure with minimal costs. 

We use [phpIPAM](https://phpipam.net/) to store our inventory like Chef run lists, environments, IP addresses, MAC addresses, etc. Hence we ended up with a simple solution: single PXE virtual machine per data center serving [kickstart](https://en.wikipedia.org/wiki/Kickstart_(Linux)) configuration files from phpIPAM. 

The process is simple enough. 

* Put all the necessary information about the new server into phpIPAM (IP/MAC addresses)
* Generate kickstart config (which is also stored in phpIPAM along with the server)
* Install OS (custom microservice downloads kickstart configuration from phpIPAM dynamically according to MAC address)
* After OS is installed, we run full Ansible playbook to converge all roles
* Later we do not run full converges because it takes much time to complete. 

We use [incremental](http://blog.donatas.net/blog/2017/03/16/ansible-dynamic-playbook/) converges where we just involved versioning control for roles to speed up the process 10x.

We also considered using [FAI](http://fai-project.org/), [Foreman](https://theforeman.org/) but those tools looked too much overengineered for our simple case. 

#### Kickstart example

```
install
auth --enableshadow --passalgo=sha512
eula --agreed
reboot
url --url http://repo.cloudlinux.com/cloudlinux/7.4/os/x86_64/
keyboard us
network --hostname=us-imm-web135.main-hosting.eu --bootproto=static --ip=<ipv4> --netmask=<netmask> --gateway=<gateway> --nameserver=<ns> --device=<mac> --ipv6=<ipv6> --ipv6gateway=<gateway6>
services --disabled=NetworkManager --enabled=network,sshd
lang en_US
rootpw --iscrypted somethingencrypted
bootloader --location=mbr --driveorder=sda
text
skipx
zerombr
clearpart --all
part /tmp --asprimary --fstype=ext4 --ondisk=sda --size=4096
part swap --fstype=swap --ondisk=sda --size=2048
part / --fstype=ext4 --grow --fsoptions="noatime" --ondisk=sda --size=1
part /home --fstype=ext4 --grow --fsoptions="noatime" --ondisk=sdb --size=1 --label=home
timezone --utc UTC
selinux --disabled

%packages --nobase --ignoremissing
@core
%end

%pre
wget -O /storcli64 http://<external>/storcli/storcli64
chmod +x /storcli64

if [ `/storcli64 /c0 /v0 show | grep -c RAID1` -eq 0 ]; then
  ssd_drives=`/storcli64 /c0 /eall /sall show | awk '/SATA SSD/ { print $1 }' | xargs echo | sed -e 's/ /,/g'`
  hdd_drives=`/storcli64 /c0 /eall /sall show | awk '/SATA HDD/ { print $1 }' | xargs echo | sed -e 's/ /,/g'`

  /storcli64 /c0 add vd type=r1 drives=$ssd_drives
  /storcli64 /c0 /v0 start init force

  /storcli64 /c0 add vd type=r10 drives=$hdd_drives pdperarray=2
  /storcli64 /c0 /v1 start init force
fi
%end

%post
mkdir -m0700 /root/.ssh/

echo 'ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAIBleHGwA07lK0/H2mJADu4kx7E9wwEoNaSlwV3ephJIgUuSqhqKPXkF8/9DOhGEDtGAVvJdkUfEWwp3P3L0q0UrPci14NiKjg3d0WuF4WXtXUZTxKuLenQyX6tP9+v0yCg4vfzyGtkWQvIr6XeVV59GhNV43LwnMbpF8KpuWy3UDw== rsa-key-20110725' > /root/.ssh/authorized_keys

chmod 0600 /root/.ssh/authorized_keys
%end
```

#### Conclusion

Just like a power company shouldn’t change its voltage every year, we believe that our clients should be able to trust our service to be stable. 

Hence we are trying to do less manual work while spending our time on improving the quality of the service.