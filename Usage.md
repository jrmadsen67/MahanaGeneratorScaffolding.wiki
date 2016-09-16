####Usage

`More complete documentation will be provided later. For the moment, because of the limited functionality, use the `
`genscaffolding.yaml file (https://github.com/jrmadsen67/MahanaGeneratorScaffolding/blob/master/genscaffolding.yml) in this repo as a working example file.`

To run the generators, once your config yaml file is set, use:

`artisan mahana-scaffolding:generate`

`NOTE: There is no rollback functionality, and existing files will not be overwritten. For that reason, you may find it easiest to first commit your basic Laravel project to git, then run the generator. This way you can clean up by simply doing a `git checkout .`  `

The yaml design file's (ie, `genscaffolding.yaml`) highest level denotes the class "type", such as "model" or "controller". The first level indentation can be thought of as a wrapper for the class(es) to be generated (ie, Book, Author). The `name` attribute will be the actual class and file name.

####Models & Migrations ('models:')

A core idea of Mahana Generator Scaffolding is that the database schema is the central part of your configuration, and shared throughout the configuration code. For this reason Models and Migrations are configured together, although Models can be created without a matching Migration. (At this time, Migrations cannot be created separately).

#####Attributes:

`name` - this will be used for both the name of class and model

`stub (optional - default: model_stub)` - this is the array key from the `mahana-scaffolding` configuration, with the path to the custom file. 

`migration (optional - default: true)` - true/false to create a migration file based on the fields below. 

`table (optional - default: left blank)` - will fill in the model `$table` variable

`pivots (optional - default: left blank)` - will create pivot tables with this table and each of a comma-separated list. For example, if `table` is "books" and `pivots: authors, tests`, `authors_books` and `books_tests` will both be created

`primary_key (optional - default: left blank)` - will fill in the model `$primary_key` variable

`fields`: Each Field in the FieldList will have its own list of attributes under the name, so that it builds like this:

    `fields:
        book_id:
            type: integer
            fillable: true` 


#####Field Attributes:

    `type` : any of the Laravel schema types

    `fillable (optional - default: false)` - true/false - add this field to the models `$fillable` array

    `dates (optional - default: false)` - true/false - add this field to the models `$dates` array

    `unique (optional - default: false)` - true/false - adds `unique()` to field in Laravel migration file

    `nullable (optional - default: false)` - true/false - adds `nullable()` to field in Laravel migration file

    `default  (optional - default: none)` - string value, even if integer or float. Parser will look at `type` and make the decision of how to parse.

`NOTE: There is a known issue with not being able to customize increment fields or turn off timestamps in the migration files that I simply haven't had time to look into very deeply yet. It is an issue with Jeffrey Way's Generators and may require that I fork that package to fix.`

####Controllers ('controllers:')

Controllers currently make use of the Laravel Controller generator, and as such only accept `name` at the moment. This is merely to show how easy the integration with existing Laravel code is, but will be expanded on as the next major area.  

#####Attributes:

`name` - this will be used for both the name of class and controller

