# flask_day3
보이시나요 짧게뽑은 도르마무..
(venv) lukascruise@choejaeheung-ui-MacBookPro flask_challenge_3 % tail -n 50 /opt/homebrew/var/mysql/*.err
2025-09-24T14:21:11.918103Z 0 [Warning] [MY-010068] [Server] CA certificate ca.pem is self signed.
2025-09-24T14:21:11.918189Z 0 [System] [MY-013602] [Server] Channel mysql_main configured to support TLS. Encrypted connections are now supported for this channel.
2025-09-24T14:21:11.921456Z 0 [ERROR] [MY-010262] [Server] Can't start server: Bind on TCP/IP port: Address already in use
2025-09-24T14:21:11.921520Z 0 [ERROR] [MY-010257] [Server] Do you already have another mysqld server running on port: 3306 ?
2025-09-24T14:21:11.921554Z 0 [ERROR] [MY-010119] [Server] Aborting
2025-09-24T14:21:13.051084Z 0 [System] [MY-010910] [Server] /opt/homebrew/opt/mysql/bin/mysqld: Shutdown complete (mysqld 9.4.0)  Homebrew.
2025-09-24T14:21:13.051121Z 0 [System] [MY-015016] [Server] MySQL Server - end.
2025-09-24T14:21:13.6NZ mysqld_safe mysqld from pid file /opt/homebrew/var/mysql/choejaeheung-ui-MacBookPro.local.pid ended
2025-09-24T14:21:21.6NZ mysqld_safe Logging to '/opt/homebrew/var/mysql/choejaeheung-ui-MacBookPro.local.err'.
2025-09-24T14:21:21.6NZ mysqld_safe Starting mysqld daemon with databases from /opt/homebrew/var/mysql
2025-09-24T14:21:21.338661Z 0 [System] [MY-015015] [Server] MySQL Server - start.
2025-09-24T14:21:21.489518Z 0 [System] [MY-010116] [Server] /opt/homebrew/opt/mysql/bin/mysqld (mysqld 9.4.0) starting as process 42451
2025-09-24T14:21:21.489527Z 0 [System] [MY-015590] [Server] MySQL Server has access to 8 logical CPUs.
2025-09-24T14:21:21.489536Z 0 [System] [MY-015590] [Server] MySQL Server has access to 17179869184 bytes of physical memory.
2025-09-24T14:21:21.491914Z 0 [Warning] [MY-010159] [Server] Setting lower_case_table_names=2 because file system for /opt/homebrew/var/mysql/ is case insensitive
2025-09-24T14:21:21.499026Z 1 [System] [MY-013576] [InnoDB] InnoDB initialization has started.
2025-09-24T14:21:21.550839Z 1 [System] [MY-013577] [InnoDB] InnoDB initialization has ended.
2025-09-24T14:21:22.597569Z 0 [ERROR] [MY-011292] [Server] Plugin mysqlx reported: 'Preparation of I/O interfaces failed, X Protocol won't be accessible'
2025-09-24T14:21:22.597841Z 0 [ERROR] [MY-011300] [Server] Plugin mysqlx reported: 'Setup of bind-address: '127.0.0.1' port: 33060 failed, `bind()` failed with error: Address already in use (48). Do you already have another mysqld server running with Mysqlx ?'
2025-09-24T14:21:22.597866Z 0 [ERROR] [MY-013597] [Server] Plugin mysqlx reported: 'Value '127.0.0.1' set to `Mysqlx_bind_address`, X Plugin can't bind to it. Skipping this value.'
2025-09-24T14:21:22.597900Z 0 [ERROR] [MY-011300] [Server] Plugin mysqlx reported: 'Setup of socket: '/tmp/mysqlx.sock' failed, can't open lock file /tmp/mysqlx.sock.lock'
2025-09-24T14:21:22.778834Z 0 [Warning] [MY-010068] [Server] CA certificate ca.pem is self signed.
2025-09-24T14:21:22.778928Z 0 [System] [MY-013602] [Server] Channel mysql_main configured to support TLS. Encrypted connections are now supported for this channel.
2025-09-24T14:21:22.780435Z 0 [ERROR] [MY-010262] [Server] Can't start server: Bind on TCP/IP port: Address already in use
2025-09-24T14:21:22.780453Z 0 [ERROR] [MY-010257] [Server] Do you already have another mysqld server running on port: 3306 ?
2025-09-24T14:21:22.780487Z 0 [ERROR] [MY-010119] [Server] Aborting
2025-09-24T14:21:23.893963Z 0 [System] [MY-010910] [Server] /opt/homebrew/opt/mysql/bin/mysqld: Shutdown complete (mysqld 9.4.0)  Homebrew.
2025-09-24T14:21:23.893996Z 0 [System] [MY-015016] [Server] MySQL Server - end.
2025-09-24T14:21:23.6NZ mysqld_safe mysqld from pid file /opt/homebrew/var/mysql/choejaeheung-ui-MacBookPro.local.pid ended
2025-09-24T14:21:32.6NZ mysqld_safe Logging to '/opt/homebrew/var/mysql/choejaeheung-ui-MacBookPro.local.err'.
2025-09-24T14:21:32.6NZ mysqld_safe Starting mysqld daemon with databases from /opt/homebrew/var/mysql
2025-09-24T14:21:32.146434Z 0 [System] [MY-015015] [Server] MySQL Server - start.
2025-09-24T14:21:32.284368Z 0 [System] [MY-010116] [Server] /opt/homebrew/opt/mysql/bin/mysqld (mysqld 9.4.0) starting as process 42556
2025-09-24T14:21:32.284378Z 0 [System] [MY-015590] [Server] MySQL Server has access to 8 logical CPUs.
2025-09-24T14:21:32.284387Z 0 [System] [MY-015590] [Server] MySQL Server has access to 17179869184 bytes of physical memory.
2025-09-24T14:21:32.285709Z 0 [Warning] [MY-010159] [Server] Setting lower_case_table_names=2 because file system for /opt/homebrew/var/mysql/ is case insensitive
2025-09-24T14:21:32.291267Z 1 [System] [MY-013576] [InnoDB] InnoDB initialization has started.
2025-09-24T14:21:32.338293Z 1 [System] [MY-013577] [InnoDB] InnoDB initialization has ended.
2025-09-24T14:21:33.449667Z 0 [ERROR] [MY-011292] [Server] Plugin mysqlx reported: 'Preparation of I/O interfaces failed, X Protocol won't be accessible'
2025-09-24T14:21:33.449865Z 0 [ERROR] [MY-011300] [Server] Plugin mysqlx reported: 'Setup of bind-address: '127.0.0.1' port: 33060 failed, `bind()` failed with error: Address already in use (48). Do you already have another mysqld server running with Mysqlx ?'
2025-09-24T14:21:33.449903Z 0 [ERROR] [MY-013597] [Server] Plugin mysqlx reported: 'Value '127.0.0.1' set to `Mysqlx_bind_address`, X Plugin can't bind to it. Skipping this value.'
2025-09-24T14:21:33.450017Z 0 [ERROR] [MY-011300] [Server] Plugin mysqlx reported: 'Setup of socket: '/tmp/mysqlx.sock' failed, can't open lock file /tmp/mysqlx.sock.lock'
2025-09-24T14:21:33.580311Z 0 [Warning] [MY-010068] [Server] CA certificate ca.pem is self signed.
2025-09-24T14:21:33.580400Z 0 [System] [MY-013602] [Server] Channel mysql_main configured to support TLS. Encrypted connections are now supported for this channel.
2025-09-24T14:21:33.582213Z 0 [ERROR] [MY-010262] [Server] Can't start server: Bind on TCP/IP port: Address already in use
2025-09-24T14:21:33.582265Z 0 [ERROR] [MY-010257] [Server] Do you already have another mysqld server running on port: 3306 ?
2025-09-24T14:21:33.582300Z 0 [ERROR] [MY-010119] [Server] Aborting
2025-09-24T14:21:34.738121Z 0 [System] [MY-010910] [Server] /opt/homebrew/opt/mysql/bin/mysqld: Shutdown complete (mysqld 9.4.0)  Homebrew.
2025-09-24T14:21:34.738193Z 0 [System] [MY-015016] [Server] MySQL Server - end.
2025-09-24T14:21:34.6NZ mysqld_safe mysqld from pid file /opt/homebrew/var/mysql/choejaeheung-ui-MacBookPro.local.pid ended
(venv) lukascruise@choejaeheung-ui-MacBookPro flask_challenge_3 %