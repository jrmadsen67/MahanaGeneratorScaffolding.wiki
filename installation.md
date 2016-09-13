####Installation

    composer require --dev "jrmadsen67/mahana-generator-scaffolding":"dev-master@dev"
    
(If this does not load jrmadsen67/mahana-generator-scaffolding, jrmadsen67/mahana-laravel5-generators & laracasts/generators, try loading them separately. Still working out a few kinks)

    
Afterwards, in your `AppServiceProvider`, add:

    public function register() {
    
		if ($this->app->environment() == 'local') {
            $this->app->register('jrmadsen67\MahanaScaffolding\MahanaScaffoldingServiceProvider');
			$this->app->register('jrmadsen67\MahanaGenerators\GeneratorsServiceProvider');
            $this->app->register('Laracasts\Generators\GeneratorsServiceProvider');
		}
    }    

The default for your generator configuration files is /scaffolding/genscaffolding.yml. You may run:

    artisan vendor:publish --provider="jrmadsen67\MahanaScaffolding\MahanaScaffoldingServiceProvider" --tag="mahana-scaffolding"
    
to create a package config file called `mahana-scaffolding.php`, where you will see:
     
         return [
             'base_dir' => 'scaffolding',
             'files' => [
                 'genscaffolding' => 'genscaffolding.yml'
             ]
         ];
         
The `base_dir` refers to the directory where you put all your own files; the `files` array is a list of those files, 
which will ALL be run (a future enhancement will allow you to specify a subset by key). 

In addition, you may create your own stubs for the Mahana Generators and specify a particular stub file for each model.

DO NOT RUN THIS unless you then finish configuring your own .stub files
 
    php artisan vendor:publish --provider="jrmadsen67\MahanaGenerators\GeneratorsServiceProvider" --tag="mahana-generators"

This will be better explained in the documentation shortly, but please understand that this is all that is required to use
your own stubs, allowing you to do things like create a parent controller with children controllers and then actually generate
based on those, different per item. 