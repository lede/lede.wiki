## Backend app and dependencies

1. Install Node per the instructions on [[Setting up the environment]].
1. Clone the FastLegS repo from the Lede project (this is our own fork of it) into a directory on your system that is NOT inside your main Lede checkout.
1. `cd` into the FastLegS directory.
1. As root, run `npm link`.
1. `cd` into the core directory under Lede
1. As user, run `npm link FastLegS`.
1. In each of the backend directories (core, indexer, scheduler, discoverer, etc), run `npm update`.
1. You should be ready to run any of the backend components!  You run them as `node <app> <path to your core/settings/settings-<username>.js file>`.