Install SessionManager Plugin
https://docs.aws.amazon.com/systems-manager/latest/userguide/install-plugin-macos-overview.html
curl "https://s3.amazonaws.com/session-manager-downloads/plugin/latest/mac_arm64/session-manager-plugin.pkg" -o "session-manager-plugin.pkg"
sudo installer -pkg session-manager-plugin.pkg -target /

sudo ln -s /usr/local/sessionmanagerplugin/bin/session-manager-plugin /usr/local/bin/session-manager-plugin
rm -rf session-manager-plugin.pkg 
Terraform Outputs
Outputs:

instance_ids = {
  "instance01" = "i-09b2a53ec5171d9b4"
}
session_manager_commands = {
  "instance01" = "aws ssm start-session --target i-09b2a53ec5171d9b4"
}

To Connect to your private EC2 instances
To connect to private instance 01
$ aws ssm start-session --target i-09b2a53ec5171d9b4 --region ap-southeast-1

Starting session with SessionId: hello-cloud-dev-programmatic-admin-vsaorutrejo5akexxljc2r7g78
$ ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute 
       valid_lft forever preferred_lft forever
2: enX0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 qdisc fq_codel state UP group default qlen 1000
    link/ether 06:ff:eb:01:e0:37 brd ff:ff:ff:ff:ff:ff
    inet 10.0.253.26/24 metric 100 brd 10.0.253.255 scope global dynamic enX0
       valid_lft 3271sec preferred_lft 3271sec
    inet6 fe80::4ff:ebff:fe01:e037/64 scope link 
       valid_lft forever preferred_lft forever
$ hostname
ip-10-0-253-26
To connect to private instance 02
$ aws ssm start-session --target i-039a8df4d71a26720

 $ ping google.com
PING google.com (74.125.130.138) 56(84) bytes of data.
64 bytes from sb-in-f138.1e100.net (74.125.130.138): icmp_seq=1 ttl=106 time=3.47 ms
64 bytes from sb-in-f138.1e100.net (74.125.130.138): icmp_seq=2 ttl=106 time=2.76 ms
64 bytes from sb-in-f138.1e100.net (74.125.130.138): icmp_seq=3 ttl=106 time=2.77 ms
64 bytes from sb-in-f138.1e100.net (74.125.130.138): icmp_seq=4 ttl=106 time=2.27 ms
64 bytes from sb-in-f138.1e100.net (74.125.130.138): icmp_seq=5 ttl=106 time=2.35 ms
