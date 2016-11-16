# Computers

Every computer should have a primary owner who will keep tabs on upgrading the OS, managing accounts, etc., and in case something goes wrong. If you are running Windows pre-8, you should have a subscription to an antivirus package (a site-licensed one is available through BU IT: http://www.bumc.bu.edu/it/2012/01/25/free-mcafee-antivirus-software-for-bu/ ). Please list the expiration date of the subscription. I presume Windows 8+ with Defender enabled is safe-ish, as is MacOS or Linux, as long as those are kept up to date? But Win and I got malware on our Macs, so at least STAY UP TO DATE! And BU also offers a site license for McAfee for MacOS, so there's that. Opinions?

Owner | Name        | OS     | Version | Build / patch? | Antivirus ends | Room | Jack     | MAC address       |
------|-------------|--------|---------|----------------|----------------|------|----------|-------------------|
Ben   | cylindrical | MacOS  | 10.12.1 |                |                | 424  | 488-099c | 00:3e:e1:c4:62:68 |
Ben   | nihilist    | Windows| 10      |       1607     |                | 424  | 488-099c | 6c:0b:84:09:45:4e |

# Lab Network

Here is a complete list of the gigabit ethernet jacks.  This lists the room number, and the jack number (printed label on the "top" of the jack).  Each jack has 4 ports.  "LL" is the lower left port in a jack, where the orientation is determined by the label (our jacks are all mounted sideways--the ethernet cables would normally emerge downward), and "LR" is the lower right port.  UL-UR-LL-LR are officially known as A-B-C-D respectively, but usually the letters are hidden.

- 402 488-009-LL
- 402 488-009-LR
- 403 488-008-LL
- 405 488-004-LR
- 416A 488-120-LR
- 420 488-099-LL
- 420 488-100-LL
- 420 488-100-LR
- 420A 488-101-LL
- 420A 488-101-LR
- 420A 488-102-LL
- 421 488-106-LL
- 421 488-106-LR
- 421 488-106-UR
- 424 488-091-LL
- 424 488-091-LR
- 424 488-092-LL
- 424 488-094-LL
- 424 488-096-LL
- 432 488-066-LR
- 432 488-067-LR
- 432 488-069-LL
- 432 488-069-LR


All other jacks and ports should be 100 Mbit/sec, if they are connected at all (many are not; look for a link light on the hardware that you connect).

Until 2016-07-07 many of them were misconfigured as 10 Mbit/sec, but this should all be resolved.

If you need fast networking, please make sure you're running off one of the above ports.  It's okay to daisychain a gigabit switch off one of those ports if you need more gigabit ports (in fact, we kind of have to do this, given how many computers we have), but we really should be documenting that here, because it can cause network errors if we get carried away.

If you still don't see the networking performance that you expect, please talk to Ben.