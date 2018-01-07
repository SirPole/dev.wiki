This repository and docker image are used solely for local development at my company with specific use case.

Although this environment might work for your use case as well (since you can omit the github key), I can't provide warranty of any sorts for you.

***

[MariaDB](https://mariadb.org) was dropped in favor of MySQL 8 because of volume mounting issues on windows, will switch to MariaDB once docker-library/mariadb#95 is resolved.