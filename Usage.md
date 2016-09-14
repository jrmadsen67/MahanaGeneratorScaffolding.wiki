####Usage

`More complete documentation will be provided later. For the moment, because of the limited functionality, use the `
`genscaffolding.yaml file (https://github.com/jrmadsen67/MahanaGeneratorScaffolding/blob/master/genscaffolding.yml) in this repo as a working example file.`

To run the generators, once your config yaml file is set, use:

`artisan mahana-scaffolding:generate`

`NOTE: There is no rollback functionality, and existing files will not be overwritten. For that reason, you may find it easiest to first commit your basic Laravel project to git, then run the generator. This way you can clean up by simply doing a `git checkout .`  `

The yaml design file's (ie, `genscaffolding.yaml`) highest level denotes the class "type", such as "model" or "controller". The first level indentation can be thought of as a wrapper for the class(es) to be generated (ie, Book, Author). The `name` attribute will be the actual class and file name.

####Models & Migrations ('models:')

A core idea of Mahana Generator Scaffolding is that the database schema is the central part of your configuration, and shared throughout the configuration code. For this reason Models and Migrations are configured together, although Models can be created without a matching Migration. (At this time, Migrations cannot be created separately).

`NOTE: There is a known issue with not being able to customize increment fields or turn off timestamps in the migration files that I simply haven't had time to look into very deeply yet. It is an issue with Jeffrey Way's Generators and may require that I fork that package to fix.`

####Controllers ('controllers:')
 


