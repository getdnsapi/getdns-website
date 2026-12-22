We regretfully announce that the getdns and Stubby projects are no longer maintained as of 2026. 1.7.3 and 0.4.3 will remain the last official releases.
Whilst we do not plan any future releases, we will continue to try to answer new issues opened in the GitHub repositories on a best effort basis.
If anyone is interested in maintaining this project in the future please contact [adopting@getdnsapi.net](adopting@getdnsapi.net) for more information.

Encrypted DNS transports are now natively supported on Windows and macOS, by systemd and on most mobile platforms.
For more details on how to configure encrypted DNS on these platforms see for example this [guide](https://blog.pwnsy.com/encrypted-dns-guide).

# getdns-website

[Lektor](https://www.getlektor.com/) and [nodejs](https://nodejs.org/) need to be installed to edit or compile this site.

## To compile the static pages.

    $ lektor build -f webpack


## To run the CMS

    $ lektor server -f webpack

The CMS is then accessible via [http://localhost:5000/](http://localhost:5000/).

