#### Please note: the port lang/hiphop-php was abandoned 28th December 2013 (v2.1) and deleted from the FreeBSD ports collection 31st August 2014 (https://www.freshports.org/lang/hiphop-php/).

This walkthrough was tested with 64-bit FreeBSD 9.2, but generally any recent 64-bit FreeBSD should do.

### Download and install the FreeBSD ports tree
If you don't have the ports tree yet, download and extract it using portsnap:
<pre>
portsnap fetch
portsnap extract
</pre>

If you already have a ports tree, you may want to update it:
<pre>
portsnap fetch update
</pre>

### Portmaster install
Install the portmaster tool (if not installed)
<pre>
cd /usr/ports/ports-mgmt/portmaster
make install clean
</pre>

Install using portmaster
<pre>
portmaster lang/hiphop-php
</pre>

### Alternative: traditional install from port
<pre>
cd /usr/ports/lang/hiphop-php
make install
</pre>

Clean-up working source after install (if desired)
<pre>
make clean
</pre>

Clean-up tarball fetched (usually stored in ${PORTSDIR}/distfiles folder)
<pre>
make distclean
</pre>