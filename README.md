# masi - Extend TYPO3's URL Handling

Masi is the missing piece for the people who want to customize _everything_ when generating URLs in TYPO3.

## Features

1. TYPO3 skips pages of type "SysFolder" and "Spacers" by default when generating the URL of subpages. _masi_ includes them by default!

2. _masi_ also ships with a new checkbox for pages, to exclude a certain page slug when generating subpages. This way, you can exclude only certain SysFolders.

There is a CLI command to migrate the options from RealURL to the _masi_ database field.

3. _masi_ evaluates PageTSconfig where you can override your values.

        TCEMAIN.pages.slug.generatorOptions {
            fields = company, city
            fieldSeparator = -
        }

4. _masi_ allows you to set a hard prefix (!) for a specific page tree via PageTS:

        TCEMAIN.pages.slug.generatorOptions {
            prefix = /wishlist/
        }

    Any prefix is added BEFORE the parent page prefix, but you can also disable the option "prefixParentPageSlug"

        TCEMAIN.pages.slug.generatorOptions {
            prefixParentPageSlug = 0
        }

Of course, all the values within the "slug" field can be changed by the editor, but it's here for convenience.


## Installation

Use it via `composer req b13/masi` or install the Extension `masi` from the TYPO3 Extension Repository.

_masi_ supports TYPO3 v12.4, v13.4, and v14, and requires PHP 8.1+.

If you want to migrate from RealURL, execute this one-time command as long as the database field `pages.tx_realurl_exclude` exists, and transfers the data to `pages.exclude_slug_for_subpages`:

    `vendor/bin/typo3 database:migrate:masi`

There is also an upgrade wizard for the Installer to execute the same functionality via the Upgrade Tool of TYPO3's Installer.

## License

As TYPO3 Core, _masi_ is licensed under GPL2 or later. See the LICENSE file for more details.

## Credits

masi was created by Benni Mack and is maintained by
[b13 GmbH](https://b13.com/?utm_source=readme&utm_medium=referral&utm_campaign=masi), Stuttgart, Germany.

It started as a show-case on what you can do with one magic hook for TYPO3 v10 and customize
so many things. TYPO3 community often requests functionality, which can be put in small and efficient
extensions, and _masi_ does exactly that, without having to burden everything into TYPO3 Core.

Thanks to Martin Kutschker for his support.

[Find more TYPO3 extensions we have developed](https://b13.com/typo3-extensions?utm_source=readme&utm_medium=referral&utm_campaign=masi)
that help us deliver value in client projects. As part of our work, we focus on
testing and best practices to ensure long-term performance, reliability, and
results in all our code.
