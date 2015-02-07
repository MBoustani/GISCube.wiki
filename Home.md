#Welcome to the GISCube wiki!


#Easy installation (vagrant)


1- [Install Vagrant](https://docs.vagrantup.com/v2/installation/) (you need version 1.5 or higher)

2- [Install VirtualBox](https://www.virtualbox.org/wiki/Downloads)

3- Download [vagrant.zip](https://github.com/MBoustani/GISCube/raw/master/vagrant.zip)

4- Unzip vagrant.zip

5- `cd vagrant`

6- `vagrant up`

7- `vagrant ssh`

8- `cd GISCube`

9- `python manage.py runserver 0.0.0.0:5050`

10- open [localhost:5050](http://localhost:5050) in browser and enjoy.

#Manual installation
##Requirements:
* [Numpy](http://www.numpy.org/)
* [GDAL](http://www.gdal.org/)
* [Django 1.7](https://www.djangoproject.com/)
* [Django-Dajaxice](http://www.dajaxproject.com/)
* [netCDF4](http://netcdf4-python.googlecode.com/svn/trunk/docs/netCDF4-module.html)
* [Pydap](http://www.pydap.org/)

##Steps to use GISCube:
* [install git](http://git-scm.com/downloads)
* install pip or easy_install
* [install numpy](http://docs.scipy.org/doc/numpy/user/install.html)
* [install GDAL](http://www.gdal.org/) with netCDF integration
* install Django 1.7
* install django-dajaxice
* install hdf5
* [install netCDF4](http://netcdf4-python.googlecode.com/svn/trunk/docs/netCDF4-module.html)
* [install Pydap](http://www.pydap.org/)
* `mkdir <project folder>`
* `git clone https://github.com/MBoustani/GISCube.git <project folder>`
* `cd <project folder>`
* `python manage.py runserver`
* open [localhost:8000](localhost:8000) at browser

#Example:
Here a example of using GISCube capabilities to do GeoSpatial processing.
[Example](https://github.com/MBoustani/GISCube/wiki/Example)