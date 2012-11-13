## Backend app and dependencies

1. Install Node per the instructions on [[Setting up the environment]].
1. Clone the FastLegS repo from the Lede project (this is our own fork of it) into a directory on your system that is NOT inside your main Lede checkout.

<pre>
    cd 
    git clone git@github.com:lede/FastLegS.git
    cd FastLegS
    npm update
</pre>
   
1. As root, run `npm link`.

<pre>
    su - 
    cd /home/user/FastLegS
    npm link
</pre>

1. As user, `cd` into the core directory and run `npm link FastLegS`

<pre>
    exit
    cd /home/user/lede/src/core
    npm link FastLegS
</pre>    

1. In each of the backend directories (core, indexer, scheduler, discoverer, notifier, db, etc), run `npm update`.

<pre>
    cd /home/user/lede/src/core
    npm update
    cd ../indexer
    npm update
    cd ../scheduler
    npm update
    cd ../discoverer
    npm update
    cd ../notifier
    npm update
    cd ../db
    npm update
</pre>

1. You should be ready to run any of the backend components!  You run them as `node <app> <path to your core/settings/settings-<username>.js file>`.

## Troubleshooting

If you encounter the following error:
```
Checking for header expat.h              : not installed 
lede/src/indexer/node_modules/nodepie/node_modules/xml2json/node_modules/node-expat/wscript:13: error: the configuration failed (see 'lede/src/indexer/node_modules/nodepie/node_modules/xml2json/node_modules/node-expat/build/config.log')
```

Install expat-devel like so:
<pre>
sudo yum install expat-devel
</pre>

Or, with apt for Ubuntu:
<pre>
sudo apt-get install expat
sudo apt-get install libexpat1-dev
</pre>

If you encounter the following error:
```
Exception: Call to 'pg_config --libdir' returned exit status 127. while trying to load binding.gyp
```

Install postgresql92-devel like so:
<pre>
sudo yum install postgresql92-devel
</pre>