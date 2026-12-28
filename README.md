# virtax-runner-test

Test only. This repository checks whether a virtax single node install can run on a GitHub Actions `ubuntu-26.04` runner, boot a busybox machine, run a command inside it, and serve a page through an allocated port.

The workflow prints the runner kernel, `/dev/kvm`, memory, disk before and after cleanup, and network card details. It frees disk space first, because the virtax worker keeps 20 GiB of its file system free and the pool file needs room beside that reserve.

No cluster state or API key is committed. `.virtax-state/` is generated inside the job and stays there.

Docs followed:

- https://docs.virtax.dev/setup/one-server
- https://docs.virtax.dev/setup/install/servers
- https://docs.virtax.dev/quickstart
