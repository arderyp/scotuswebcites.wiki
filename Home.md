# Known Issues
* archiving YouTube and other video hosting sites

# Example Cron Jobs:
```
MAILTO="scotuswebcites@gmail.com"
0       01      * *     1-5 /opt/web/scotuswebcites/scripts/dailybackup.sh /opt/data/backups
0       02      * *     1-5 /opt/web/scotuswebcites/scripts/notifysubscribers.sh
0       05-22   * *     1-5 /opt/web/scotuswebcites/scripts/discover.sh

```
