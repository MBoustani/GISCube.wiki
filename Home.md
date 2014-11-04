#Welcome to the GISCube wiki!


##Requirements:
* [Numpy](http://www.numpy.org/)
* [GDAL](http://www.gdal.org/)
* [Django 1.6.8](https://www.djangoproject.com/)
* [Django-Dajaxice](http://www.dajaxproject.com/)
* [netCDF4](http://netcdf4-python.googlecode.com/svn/trunk/docs/netCDF4-module.html)


##Steps to use GISCube:

* [install git](http://git-scm.com/downloads)
* install pip or easy_install
* [install numpy](http://docs.scipy.org/doc/numpy/user/install.html)
* [install GDAL](http://www.gdal.org/) with netCDF integration
* [install Django 1.6.8](https://docs.djangoproject.com/en/dev/topics/install/)
* install django-dajaxice `pip install django_dajax`
* replace "simplejson" to "json" in view.py for "dajaxice"
* install hdf5
* [install netCDF4](http://netcdf4-python.googlecode.com/svn/trunk/docs/netCDF4-module.html)
* `mkdir <project folder>`
* `git clone https://github.com/MBoustani/GISCube.git <project folder>`
* `cd <project folder>`
* `python manage.py runserver`