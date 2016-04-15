AIXLVM Chef project has a test strategy organized into 3 parts

# Recipe test
This part is composed by an test chef recipe and a script to launch it.
In first step, we configure AIX machine with disks/volumes needed.
We launch a test recipe that produce a _nominal scenario_ for LVM in AIX
In the end, we control that disks/volumes had changed.

# Integration tests
In this part, we test a Ruby classes, used by LWRP of chef, but only with Ruby infrastructure.
All system access are simulate with a fake object.
In this part, we can simulate all situation of disks/volumes without to have real configuration.

# Unit tests
In this part, we test basic system access.
It's just a set of control to check that AIX has correct response to simulate it in integration test part.
