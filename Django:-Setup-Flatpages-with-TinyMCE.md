# 1.  Setup FLATPAGES with Tiny
a. Install the sites framework by adding 'django.contrib.sites' to your INSTALLED_APPS setting, if it’s not already in there.
* Also make sure you’ve correctly set SITE_ID to the ID of the site the settings file represents.
* This will usually be 1 (i.e. SITE_ID = 1, but if you’re using the sites framework to manage multiple sites, it could be the ID of a different site.
b. Add 'django.contrib.flatpages' to your INSTALLED_APPS setting.
c. Add 'django.contrib.flatpages.middleware.FlatpageFallbackMiddleware' to your MIDDLEWARE_CLASSES setting.
d. Run the command manage.py makemigrations and migrate, setup superuser and start server  
` python manage.py makemigrations <app>`     
`python manage.py migrate`   
`python manage.py createsuperuser (gbellak djangogabor)`  
`go to http://127.0.0.1:8000/admin/`

e. log in
f. edit site (change examle.com to 127.0.0.1:8000)
g. add a flatpage (url /flatpages/test/ e.g.)
h. in your template directory, just create a flatpages directory containing a file default.html (see flatpages documentation for content)
i. create /admin/flatpages/flatpage directory in the template folder
j. copy the file 'change_form.html' from './django/contrib/admin/templates/admin'
k. edit the form, add (in the header):
`    <script src='//cdn.tinymce.com/4/tinymce.min.js'></script>`   
`<script>`   
`tinymce.init({`   
`selector: '#id_content',`   
`plugins: [`   
`'advlist autolink link image lists charmap print preview hr anchor pagebreak spellchecker',`   
`'searchreplace wordcount visualblocks visualchars code fullscreen insertdatetime media nonbreaking',`   
`'save table contextmenu directionality emoticons template paste textcolor'`   
`],`    
`});`    
`</script>`
