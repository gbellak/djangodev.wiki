# Activate admindocs
a. Add django.contrib.admindocs to your INSTALLED_APPS.
b. Add url(r'^admin/doc/', include('django.contrib.admindocs.urls')) to your urlpatterns.   
* Make sure it’s included before the r'^admin/' entry, so that requests to /admin/doc/ don’t get handled by the latter entry.   
* also: from django.conf.urls import url, include
  
c. Install the docutils Python module (http://docutils.sf.net/). (download and expand tarball, as admin run: python setup.py install)   
d. (Optional: Using the admindocs bookmarklets requires django.contrib.admindocs.middleware.XViewMiddleware to be installed.)
