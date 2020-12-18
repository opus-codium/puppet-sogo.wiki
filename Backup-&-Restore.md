Reference:
https://sogo.nu/support/faq/how-can-i-backuprestore-my-user-data.html

### Backup data

```sh-session
user@host ~ $ sogo-tool backup SOGo ALL
```

`sogo-tool backup` generates a directory with a file per user:

```sh-session
user@host ~ $ tree SOGo
SOGo
├── romain
└── virginie
```

### Restore data

Start SOGo so that the basic database table are setup.  Then restore each user with `sogo-tool restore`:

```sh-session
user@host ~ $ /usr/local/GNUstep/Local/Tools/Admin/sogo-tool restore -f ALL ./SOGo romain
user@host ~ $ /usr/local/GNUstep/Local/Tools/Admin/sogo-tool restore -f ALL ./SOGo virginie
user@host ~ $ /usr/local/GNUstep/Local/Tools/Admin/sogo-tool restore -p ./SOGo romain
user@host ~ $ /usr/local/GNUstep/Local/Tools/Admin/sogo-tool restore -p ./SOGo virginie
```