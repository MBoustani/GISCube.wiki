#Welcome to the GISCube wiki!


#Easy installation (vagrant)

1- [Install Vagrant](https://docs.vagrantup.com/v2/installation/)

2- Download [vagrant.zip](https://github.com/MBoustani/GISCube/raw/master/vagrant.zip)

3- Unzip vagrant.zip

4- `cd vagrant`

5- `vagrant init`

6- `vagrant up`

7- `vagrant ssh`

8- `git clone https://github.com/MBoustani/GISCube.git GISCube`

9- `python GISCube/manage.py runserver 0.0.0.0:5050`

10- open [localhost:5050](localhost:5050) in browser and enjoy.

#Manual installation
##Requirements:
* [Numpy](http://www.numpy.org/)
* [GDAL](http://www.gdal.org/)
* [Django 1.7](https://www.djangoproject.com/)
* [Django-Dajaxice](http://www.dajaxproject.com/)
* [netCDF4](http://netcdf4-python.googlecode.com/svn/trunk/docs/netCDF4-module.html)

##Steps to use GISCube:
* [install git](http://git-scm.com/downloads)
* install pip or easy_install
* [install numpy](http://docs.scipy.org/doc/numpy/user/install.html)
* [install GDAL](http://www.gdal.org/) with netCDF integration
* install Django 1.7
* install django-dajaxice
* replace "simplejson" to "json" in view.py for "dajaxice"
* install hdf5
* [install netCDF4](http://netcdf4-python.googlecode.com/svn/trunk/docs/netCDF4-module.html)
* `mkdir <project folder>`
* `git clone https://github.com/MBoustani/GISCube.git <project folder>`
* `cd <project folder>`
* `python manage.py runserver`
* open `localhost:8000` at browser