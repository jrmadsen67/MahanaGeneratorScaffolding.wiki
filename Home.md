Welcome to the MahanaGeneratorScaffolding wiki!

You can read about the thought behind this in more depth here: http://codebyjeff.com/blog/2016/08/introducing-mahana-generator-scaffolding . Essentially, it is a library that will convert a .yaml file into an array, then build out the various commandlines you would use with `artisan` to create boilerplate classes and migrations.
 
Unlike what exists in Laravel now, however, it is being designed to work with a variety of enhanced Generators and 
 stubs to give you a much more customized and complete output than what can currently be achieved.
 
At the moment, it supports:
 
    https://github.com/laracasts/Laravel-5-Generators-Extended (partial implementation for migrations)
    
    https://github.com/jrmadsen67/mahana-laravel5-generators (enhanced Model generation)
     
    native Laravel Controller generator 

Additional features are really little more than string parsing, so virtually anything that would be helpful can be added.
I'm working furiously on them.



[Installation](Installation)

[Usage](Usage)

[Example Usage](Example-Usage)