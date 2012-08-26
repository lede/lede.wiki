## Backend app and dependencies

1. Install Node per the instructions on [[Setting up the environment]].
1. Clone the FastLegS repo from the Lede project (this is our own fork of it) into a directory on your system that is NOT inside your main Lede checkout.
1. `cd` into the FastLegS directory.
1. As root, run `npm link`.
1. `cd` into the core directory under Lede
1. As user, run `npm link FastLegS`.
1. In each of the backend directories (core, indexer, scheduler, discoverer, notifier, npm, etc), run `npm update`.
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