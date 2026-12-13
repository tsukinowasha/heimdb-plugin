=== HeimDB ===
Contributors: tsukinowa
Tags: staging, database, branch, merge, restore
Requires at least: 6.0
Tested up to: 7.1
Requires PHP: 8.2
Stable tag: 0.3.4
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Branches, diffs, conflict resolution, merges, time travel and restores of the HeimDB database, from wp-admin and wp-cli.

== Description ==

[HeimDB](https://github.com/tsukinowasha/heimdb) is a MySQL-compatible database server with branches and time travel. This plugin brings its procedures (`CALL heimdb_*`) out of SQL and into wp-admin and wp-cli.

**This plugin requires a WordPress site whose database runs on HeimDB 0.3.0 or later.** On MySQL or MariaDB it has nothing to operate: its screens only show an error and the setup steps.

* Create and delete branches, set their limits, and create branch-only users
* Diff against the parent (per table, per row, and both sides of one row), resolve conflicts, dry-run and merge
* Pull the parent's changes into a branch
* Time travel: changes since a time, one row then and now, restore (with a preview), and branch from a past time
* One-click undo right after a merge, sync or restore
* Tables excluded from merges, backups, GC, rebuilding old indexes, and `heimdb_status`
* Hooks before and after merges, syncs, restores and branch changes

On a multisite network (HeimDB 0.3.3 and later), create and delete subsites on production: a subsite created or deleted on a branch is not merged.

A staging site points WordPress at a branch database (such as `wordpress@staging`). It can diff its own branch, resolve conflicts one row at a time, and restore, as a branch-only user. Merging and everything else is done from the production site.

The plugin talks only to the database server that the site is configured to use (or `HEIMDB_ADMIN_HOST`). It sends no data to any other service.

Source code, bug reports and the full documentation: [github.com/tsukinowasha/heimdb-plugin](https://github.com/tsukinowasha/heimdb-plugin).

== Installation ==

1. Run the site's database on HeimDB 0.3.0 or later.
2. Install and activate the plugin.
3. Only an administrator of HeimDB (with the SUPER privilege) can call the procedures. Keep WordPress itself on the site user, and give only this plugin an administrator connection in `wp-config.php`:

    define( 'HEIMDB_ADMIN_USER', 'root' );
    define( 'HEIMDB_ADMIN_PASSWORD', '...' );
    define( 'HEIMDB_ADMIN_HOST', 'heimdb-host:3306' ); // optional, DB_HOST if omitted

Without `HEIMDB_ADMIN_USER`, the plugin connects as `DB_USER`.

Anyone who can run PHP on the site can read these constants. Put them only on the site that manages branches (usually production), not on staging sites. A staging site connects as a branch-only user created with `wp heimdb branch grant`.

== Frequently Asked Questions ==

= Does it work with MySQL or MariaDB? =

No. Branches, merges and time travel are features of HeimDB itself. The plugin is a front end for them.

= Why does the plugin open its own database connection? =

HeimDB's procedures need an administrator, while WordPress itself should keep using the site user. The procedures also return several result sets and error numbers that `$wpdb` cannot read, so the plugin opens a second connection with mysqli, only for `CALL heimdb_*` and a few reads around it.

= Who can use the screens? =

Users with `manage_options` (`manage_network_options` on multisite). Change it with the `heimdb_capability` filter.

= Can I undo a merge? =

Yes. The notice after a merge, sync or restore has an undo button, and wp-cli prints the undo command. Later, restore to a time before the operation on the time travel screen.

= Which wp-cli commands are there? =

`wp heimdb branch`, `diff`, `resolve`, `merge`, `sync`, `changes`, `row`, `restore`, `exclude`, `status`, `backup`, `gc` and `rebuild-indexes`. See `wp help heimdb`.

== Changelog ==

= 0.3.4 =
* Support HeimDB 0.3.3 and 0.3.4: on multisite, show the `subsite not merged` and `subsite not synced` statuses, and read rows of `wp_sitemeta` named by `site_id` and `meta_key`.

= 0.3.2 =
* Support HeimDB 0.3.2: sync does not copy comments and users, and removing a pattern from the tables excluded from merges is refused while there are branches.

= 0.3.1 =
* Support HeimDB 0.3.1.

= 0.3.0 =
* First release, for HeimDB 0.3.0.
