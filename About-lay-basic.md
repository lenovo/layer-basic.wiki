Welcome to the layer-basic wiki!

the lay-basic was designed suitable for both ubuntu and centos

But so far (2017-07-21),we can only make it works on centos7 with python2 and ubuntu with python3.Therefor, we will still need to change the code when we decide to use it on centos7. Here's code we should focus below:

in layer-basic/hooks/

[root@localhost hooks]# grep python ./*
./config-changed:#!/usr/bin/env python3
./hook.template:#!/usr/bin/env python3
./install:#!/usr/bin/env python3
./leader-elected:#!/usr/bin/env python3
./leader-settings-changed:#!/usr/bin/env python3
./start:#!/usr/bin/env python3
./stop:#!/usr/bin/env python3
./update-status:#!/usr/bin/env python3
./upgrade-charm:#!/usr/bin/env python3

`
<pre>[root@localhost hooks]# grep python ./*
./config-changed:#!/usr/bin/env python3
./hook.template:#!/usr/bin/env python3
./install:#!/usr/bin/env python3
./leader-elected:#!/usr/bin/env python3
./leader-settings-changed:#!/usr/bin/env python3
./start:#!/usr/bin/env python3
./stop:#!/usr/bin/env python3
./update-status:#!/usr/bin/env python3
./upgrade-charm:#!/usr/bin/env python3
</pre>
`
