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

####Customized Stubs
In addition, you may create your own stubs for the Mahana Generators and specify a particular stub file for each model.

DO NOT RUN THIS unless you then finish configuring your own .stub files. This will create a file at `config/mahana-generators.php` that contains a stub pointing to the wrong place you need to override, so things will fail if you do not. It's on the TODO list.
 
    php artisan vendor:publish --provider="jrmadsen67\MahanaGenerators\GeneratorsServiceProvider" --tag="mahana-generators"

If you look in the config file, you will see a simple array:

`return [
    'model_default' => __DIR__ . '/../src/stubs/model.stub',
];`

Replace the value with the path to your own model stub. In addition, you may add any number of stubs of your own making, and point each item in your yaml file with the `stub` attribute, as in:

`stub: model_default`
 