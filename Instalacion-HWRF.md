 Requerimientos para el modelo HWRF:

# Compiladores

`sudo apt install gcc gfortran`


# COMPONENTES DEL MODELO HWRF
El modelo HWRF  consiste de 9 componentes: 

   * WRFV3 – Weather Research and Forecasting model
   * WPSV3 – WRF Preprocessing System
   * UPP – Unified Post-Processor
   * GSI – Gridpoint Statistical Interpolation
   * hwrf-utilities – Vortex initialization, utilities, tools, and supplemental libraries
   * gfdl-vortextracker– Vortex tracker
   * ncep-coupler – Ocean/atmosphere coupler
   * pomtc – Tropical cyclone version of MPIPOM
   * HWRF Run Component

1.El código fuente  de los componentes antes mencionados se descargaron  de la página: https://dtcenter.org/HurrWRF/users/downloads/index.php
(se descargó la versión V3.8a(November, 2016)).

    * HWRF Utilities: HWRF_v3.8a_hwrf-utilities.tar.gz
    * POM-TC: HWRF_v3.8a_pomtc.tar.gz
    * NCEP Coupler: HWRF_v3.8a_ncep-coupler.tar.gz
    * GFDL Vortex Tracker: HWRF_v3.8a_gfdl-vortextracker.tar.gz
    * GSI: HWRF_v3.8a_GSI.tar.gz
    * WRF: HWRF_v3.8a_WRFV3.tar.gz
    * WPS: HWRF_v3.8a_WPSV3.tar.gz
    * UPP: HWRF_v3.8a_UPP.tar.gz
    * HWRF Run: HWRF_v3.8a_hwrfrun.tar.gz 
Descomprimir cada archivo en: /home/laura/numerical_model/hwrf

# LIBRERIAS
1. El modelo requiere las siguientes paqueterías o librerias:

    * mpich-3.0.4
    * netcdf-4.1.3
    * Jasper-1.900.1
    * zlib-1.2.7 
Se descargaron el la carpeta: /usr/local/Numerical_Models/HWRF/librerias
2. Cada libreria se hizo lo siguiente: Colocar cada comando en consola.Recordar que son comandos cuando se tiene bach.


    *  netcdf-4.1.3
      1. export DIR=/usr/local/Numerical_Models/WRF/LIBRARIES
      2. export CC=gcc
      3.export FC=gfortran
     export FCFLAGS=-m64
     export F77=gfortran
     export FFLAGS=-m64
     tar xzvf netcdf-4.1.3.tar.gz #or just .tar if no .gz
     export DIR=/usr/local/Numerical_Models/HWRF/librerias
     cd netcdf-4.1.3
     ./configure —prefix=$DIR/netcdf --disable-dap --disable-netcdf-4 —disable-shared
     make
     make install
     export PATH=$DIR/netcdf/bin:$PATH
     export NETCDF=$DIR/netcdf
     cd ..
    

    * Jasper-1.900.1
    tar xzvf jasper-1.900.1.tar.gz
    cd jasper-1.900.1
   ./configure --prefix=$DIR/grib2
    make
     make install
     cd ..

   * zlib-1.2.7 
     tar xzvf libpng-1.2.50.tar.gz
      cd libpng-1.2.50
      ./configure --prefix=$DIR/grib2
      make
      make install
      cd ..


# Código fuente
***
