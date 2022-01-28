We encountered an issue where the user service was returning error code 500s when trying to load into the PASS web application. Digging into the logs, we discovered that the user service was reporting errors of duplicate user objects. Now we need to investigate Fedora for duplicates then force a re-index of elastic search, once the duplicates are resolved.

We will try using this tool that Elliot made: https://github.com/emetsger/dupe-checker

To build, you'll need Golang installed locally. Just run `go build` and you should be good to use the tool.

We can't directly run the tool on the OPS server, because of how old it is (the server's GlibC is too old). Instead we need to use SSH tunnels to map the fcrepo and elasticsearch URLs from the OPS machine to your local machine.
  * `ssh -L localhost:8080:<fcrepo_rest_url>:8080 -L localhost:9200:<es_index>:80 -i ~/.ssh/id_rsa user@host`
    Please first make sure the remote URLs you're mapping are correct. I.e. note the difference between test and prod servers
    Running this will open a session on the remote machine. At the same time, you can open a new terminal on your host and use the mapped localhost ports as if they were the remote ports.
    * `-L <local>:<remote>` - map remote to local
    * `-i <file>` - use RSA key found in the file for auth
  * After you open the SSH tunnels using the command above, you can run the dupe-checker
    `</path/to/tool> -starturi http://localhost:8080/fcrepo/rest -indexuri http://localhost:9200/pass/_search -dsn file:./passrdc.db?mode=rwc`
    You'll need sqlite installed locally. The tool will create `./passrdc.db` database if it doesn't already exist


From the code, all these arguments have default values, but `-starturi` and `-indexuri` defaults will not be usable in real world scenarios

Running the Duplicate Checker
ENV variables:
  * HTTP_TIMEOUT_MS : request timouts in milliseconds
  * FCREPO_BASE_URI : fedora URI, overridden by '-starturi'
  * FCREPO_INDEX_BASE_URI : elasticsearch index URI, overridden by '-indexuri'
  * FCREPO_USER : Fedora admin username (includes a default value)
  * FCREPO_MAX_CONCURRENT_REQUESTS : (default: 5)

CLI arguments:
  * -starturi <url> : fedora URI, overrides `FCREPO_BASE_URI` env var (default: http://fcrepo:8080/fcrepo/rest)
  * -indexuri <url> : elasticsearch index URI, overrides `FCREPO_INDEX_BASE_URI` env var (default: http://fcrepo:8080/fcrepo/rest)
  * -dsn </file/path> : path to find or create the tool results database (default: file:/tmp/passrdc.db)

I would see this kind of error when trying to run the tool:

```
Unable to write /tmp/container-1771511926.n3: context deadline exceeded (Client.Timeout or context cancellation while reading body)
```

This likely refers to HTTP timeout(s) when retrieving results from Fedora. Increasing the timeout to 1 hour (HTTP_TIMEOUT_MS=3600000) seemed to be enough to get past these errors. As a reminder, you can set environment variables at the time you invoke the tool like:

``` bash
HTTP_TIMEOUT_MS=3600000 ./dupe-checker -starturi <fcrepo_url> -indexuri <es_url>
```



After the tool runs, its results will be stored in a sqlite database, optionally specified by the `-dsn` property. I found that the tool accidentally matched relative and absolute URLs as duplicates, marking one per entity in Fedora. We can filter these out in the DB by filtering out those rows where the `source` column value is found within the `target` value. Open the SQLite3 shell


``` bash
SELECT target FROM dupes WHERE target NOT LIKE '%' || source;
SELECT target FROM dupes WHERE target NOT LIKE '%' || source AND passType = 'Grant';
```

The top statement will retrieve all rows, where the bottom row will retrieve only rows for Grants. Substitute Grant for any other PASS data type (User, Funder, Submission, etc)