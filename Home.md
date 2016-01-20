# ipmi(4) improvement for OpenBSD

## What is this?

This mainly provides ipmitool-compatible `/dev/ipmiN` support for OpenBSD.

## Why is `/dev/ipmiN` for?

It provides to userland the ability to access host's BMC controller.  In most cases users/admins can talk to IPMI (BMC) via network, but in other (rare) cases you can't.

`/dev/ipmiN` is designed to provide a generic interface to execute any IPMI command.