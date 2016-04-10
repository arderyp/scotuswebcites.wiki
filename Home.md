# Example Cron Jobs:
```
/opt/web/scotuswebcites/scripts/dailybackup.sh /opt/data/backups
/opt/web/scotuswebcites/scripts/notifysubscribers.sh
/opt/web/scotuswebcites/scripts/discover.sh

MAILTO="scotuswebcites@gmail.com"
0 05-22 * * 1-5 /opt/web/scotuswebcites/scripts/discover.sh

```
