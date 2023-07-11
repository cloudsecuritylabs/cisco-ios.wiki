Welcome to the cisco-ios wiki!

# Modes
- User EXEC mode
- Privilege EXEC mode
- Global config mode
- Interface config mode

```
Switch>enable
Switch#configure terminal 
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#
```

```
Switch#show mac address-table 
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----

   1    0001.4300.1917    DYNAMIC     Fa0/1
   1    0001.43a9.c89e    DYNAMIC     Fa0/3
   1    0001.97d6.001c    DYNAMIC     Fa0/2
```

# Initial device config
```
Switch#configure terminal 
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#hostname secure-switch
secure-switch(config)#
```

# Enable password to access "enable" mode - use secret not the password!
```
secure-switch(config)#enable secret student
secure-switch(config)#enable password student2
secure-switch#show run
enable secret 5 $1$mERr$R6OFkgKa9A/EYCuuNq6sH.
enable password student2

```
# Create user account
```
secure-switch(config)#username basu password student
secure-switch(config)#username abasu secret astudent
```
## secret is better. run show run to understand!
```
username abasu secret 5 $1$mERr$1Q8yBjVbkkltKEdINnMpZ/
username basu privilege 1 password 0 student
```

# Add a security banner
```
secure-switch(config)#banner motd #This is basu property#
```

# Encrypt passwords
```
secure-switch(config)#service password-encryption

enable secret 5 $1$mERr$R6OFkgKa9A/EYCuuNq6sH.
enable password 7 0832585B0D1C0B0340
!
username abasu secret 5 $1$mERr$1Q8yBjVbkkltKEdINnMpZ/
username basu privilege 1 password 7 0832585B0D1C0B03
```

# save device config
```
secure-switch#copy running-config startup-config 
Destination filename [startup-config]? 
Building configuration...
[OK]
```

# Enable authentication on console port
```
secure-switch#configure terminal 
Enter configuration commands, one per line.  End with CNTL/Z.
secure-switch(config)#line console 0
secure-switch(config-line)#login local 
```

# show interface details
```
secure-switch#show interfaces fa0/1
```

# Backup device config
```
copy running config tftp:
```

# Port Security
- must be configured from the interface config mode
- change the mode of the port to "access" mode -> switchport mode access
- switchport port-security
- show port-security
- show port-security fa0/1