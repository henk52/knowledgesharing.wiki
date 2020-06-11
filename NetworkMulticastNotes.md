# Network multicast notes


## Troubleshooting

#### mrouted warning - Cannot join group 224.0.0.4 on interface 10.1.1.254: No buffer space available

Fix:
sudo sysctl -w net.ipv4.igmp_max_memberships=60

See: https://community.ui.com/questions/No-buffer-space-available/2a427f15-2ed3-41f1-aae6-825a9f16c7f3?page=1

```
sudo mrouted -f
mrouted: 06:50:32.883 warning - Cannot join group 224.0.0.4 on interface 10.1.1.254: No buffer space available
mrouted: 06:50:32.883 warning - Cannot join group 224.0.0.2 on interface 10.1.2.254: No buffer space available
mrouted: 06:50:32.883 warning - Cannot join group 224.0.0.4 on interface 10.1.3.254: No buffer space available
mrouted: 06:50:32.883 warning - Cannot join group 224.0.0.2 on interface 10.1.4.254: No buffer space available
```

#### mrouted: 06:56:38.500 warning - too many vifs, ignoring catapultb1.26

See: https://github.com/troglobit/pimd/issues/39

 sudo mrouted -r

