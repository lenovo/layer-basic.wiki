Welcome to the layer-basic wiki!

the lay-basic was designed suitable for both ubuntu and centos

But so far (2017-07-21),we can only make it works on centos7 with python2 and on ubuntu with python3.Therefor, we will still need to change the code on time when we decide to use it on centos7. Here's code we should focus below after we deploy the charm on centos7(site1~4):

<br /><b>site 1:</b>
<br />in layer-basic/hooks/
<pre>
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
</pre>
here's the command we can use to make it suitable for centos7:
<pre>
sudo find ./ -type f | grep "\.py$" | xargs sed -i 's@^#!/usr/bin/env python3$@#!/usr/bin/env python@g'
</pre>

<br /><b>site 2:</b>
<br />in /usr/lib/python2.7/site-packages/charms/reactive/relations.py
<pre>
class RelationBase(object, metaclass=AutoAccessors):
</pre>
-->[modify into below]
<pre>
class RelationBase(object):
    __metaclass__=AutoAccessors
</pre>

<br /><b>site 3:</b>
<br />in /usr/lib/python2.7/site-packages/charmhelpers/fetch/__init__.py
<pre>
elif __platform__ == "centos":
    yum_search = fetch.yum_search

</pre>
-->[modify into below]
<pre>
elif __platform__ == "centos":
    yum_search = fetch.yum_search
    apt_install = fetch.install
    apt_update = fetch.update
</pre>

<br /><b>site 4:</b>
<br />in /usr/lib/python2.7/site-packages/charmhelpers/fetch/__init__.py
<pre>
filter_installed_packages = fetch.filter_installed_packages
install = fetch.apt_install
upgrade = fetch.apt_upgrade
update = _fetch_update = fetch.apt_update
purge = fetch.purge
</pre>
-->[modify into below]
<pre>
filter_installed_packages = fetch.filter_installed_packages
install = fetch.install
upgrade = fetch.upgrade
update = _fetch_update = fetch.update
purge = fetch.purge
</pre>