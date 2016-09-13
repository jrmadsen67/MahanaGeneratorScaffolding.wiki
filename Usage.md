####Usage

More complete documentation will be provided later. For the moment, because of the limited functionality, use the 
genscaffolding.yaml file (https://github.com/jrmadsen67/MahanaGeneratorScaffolding/blob/master/genscaffolding.yml) in this repo as a working example file.

You can see from this sample file the currently available options:

`stub:` is the name of the stub file you wish to use, so that each can be individually generated. Output path is a TODO. I think the other options are easy enough to work out while the docs are TODO.

From the commandline, 

    `artisan mahana-scaffolding:generate`
    
will run the actual command to generate everything.    
 
NOTE: There is no rollback functionality, and existing files will not be overwritten. For that reason, you may find it
 easiest to first commit your basic Laravel project to git, then run the generator. This way you can clean up by simply
doing a `git checkout .`   

NOTE: There is a known issue with not being able to customize increment fields or turn off timestamps in the migration
files that I simply haven't had time to look into very deeply yet. It is an issue with Jeffrey Way's Generators and may 
require that I fork that package to fix.
