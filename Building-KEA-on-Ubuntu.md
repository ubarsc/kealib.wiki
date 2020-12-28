#Building libkea on Ubuntu#
first of all, we need an installation of GDAL on the system.
GDAL/OGR is available from the Ubuntu-GIS repository. To install both the C++ library and the command line utilities:
```
sudo apt-get install libgdal-dev libproj-dev gdal-bin libhdf5-dev
```


libkea needs to be compiled from source. First, let's install the necessary tools to compile software from source:
```
sudo apt-get install mercurial git build-essential cmake-curses-gui
```
We can then get the source directly from the public code repository. Mercurial is used to manage their code:
```
cd /usr/local/src
sudo hg clone https://bitbucket.org/chchrsc/kealib
cd kealib/trunk
sudo ccmake .
```
At this point, it is necessary to point cmake to the directories for the GDAL and HDF5 libraries on which it depends:
```
    BUILD_SHARED_LIBS                ON                                           
    CMAKE_BUILD_TYPE                 Release                                      
    CMAKE_INSTALL_PREFIX             /usr/local                                   
    GDAL_INCLUDE_DIR                 /usr/include/gdal                            
    GDAL_LIB_PATH                    /usr/lib                                     
    HDF5_INCLUDE_DIR                 /usr/include/hdf5/serial                     
    HDF5_LIB_PATH                    /usr/lib/x86_64-linux-gnu/hdf5/serial        
    HDF5_STATIC_LIBS                 OFF                                          
    KEAHDF5_STATIC_LIBS              OFF                                          
    LIBKEA_HEADERS_DIR               ../include                                   
    LIBKEA_LIB_PATH                  ../src                                       
    LIBKEA_WITH_GDAL                 ON
```

Press c to configure, then g to generate the Makefile, then launch the compilation:
```
sudo make
sudo make install
```
The KEA plugin can then be linked with the other GDAL plugins. To do so, put the follwing lines at the end of your ~/.bashrc file:
```
export GDAL_DRIVER_PATH=/usr/local/lib/gdalplugins
```

Then reload your bashrc:
```
source ~/.bashrc
```
To install for all users on the machine: On Ubuntu, you can use the /etc/environment file instead of ~/.bashrc. Other distributions might use /etc/profile.

### Test the install ###

```
you@yourlinuxbox:/usr/local/src/kealib/trunk$ gdalinfo --formats | grep KEA
  KEA (rw+): KEA Image Format (.kea)
```