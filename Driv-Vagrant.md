Running development sites on vagrant is simple. The beauty comes from the customisation we're allowed, especially if you've currently using something like MAMP to run your sites.

The benefits are that we get to run `.sql` files against the database when we run vagrant. This allows us to customise development sites to our personal machines:

- Passwords can be set to a development password so you can test all accounts
- Products can be populated and set to a multitude of variations to allow testing
- Revert any changes you've made after `vagrant up` by `vagrant destroy`, this allows you to upgrade a full website and test new features without affecting the database from your original file.

The list can go on, but this wiki is here to help you understand how to get to grips with vagrant and our setup.