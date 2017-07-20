

## 1. Check out CESM
 - Visit: 
[http://www.cesm.ucar.edu/models/register/register.html](http://www.cesm.ucar.edu/models/register/register.html)

In the remainder of this page, ```$CESM_SRC_DIR``` is the path to your local copy of CESM source code.

## 2. Update the repositories

#### 2.1. Update CIME: 
Get the latest version of CIME and switch to ```altuntas/mom6``` branch:

```
cd $CESM_SRC_DIR
rm -rf cime
git clone https://github.com/ESMCI/cime.git
cd cime
git checkout altuntas/mom6
```
#### 2.2. Get MOM6-cases: ($CESM_SRC_DIR/components/mom):
Clone ```NCAR/MOM6-cases``` in ```$CESM_SRC_DIR/components```, rename it ```mom``` and switch to ```dev/cesm``` branch. (**For developers:** Fork ```NCAR/MOM6-cases``` and clone your copy instead. Test and commit your changes and submit a pull request.)
```
cd $CESM_SRC_DIR/components
git clone --recursive https://github.com/NCAR/MOM6-cases.git mom
cd mom
git checkout dev/cesm
```

**If you are on hobart:** Change line 82 in ```$CESM_SRC_DIR/components/mom/cime_config/buildlib``` as follows:

    os.path.join(srcroot,"components","mom","src","mkmf","templates","hobart-mpi.mk")

#### 2.3. Update MOM6: ($CESM_SRC_DIR/components/mom/src/MOM6):
MOM6 is a submodule of MOM6-cases. CD to MOM6 directory and check out dev/ncar branch as follows. (**For developers:** Fork ```NCAR/MOM6``` and replace $CESM_SRC_DIR/components/mom/src/MOM6 with the clone of your repo. Test and commit your changes and submit a pull request.)
```
cd $CESM_SRC_DIR/components/mom/src/MOM6
git checkout dev/ncar
```
## 3. Create a case:

- Make sure to set your Project ID as an environment variable. For bash, for instance:
```      
export PROJECT=XXXXXX
```

  - Execute ```create_newcase``` script as follows:
```
cd $CESM_SRC_DIR/cime/scripts
./create_newcase --case [YOUR-CASE-NAME] --compset CMOM --res T62_g16 --run-unsupported
```
[YOUR-CASE-NAME] may be any arbitrary name. An example case name that follows the [CESM Naming Convention](http://www.cesm.ucar.edu/models/cesm2.0/cesm/casename_conventions_cesm.html): ```cmom.e20.CMOM.T62_g16.001``` 


- Setup and build the case:
```
cd [YOUR-CASE-NAME]
./case.setup
./case.build
```

- Set the job wallclock time and submit the job:
```
./xmlchange JOB_WALLCLOCK_TIME=00:05:00
```
- Copy the input files :

   ***On Cheyenne:***
```
cp -r /glade/scratch/altuntas/cmom_inputs/* /glade/scratch/[YOUR-USER-NAME]/[YOUR-CASE-NAME]/run/
```

- Submit the case:
```
./case.submit
```

For detail instructions, see [CIME Documentation](http://esmci.github.io/cime/users_guide/create-a-case.html).





    