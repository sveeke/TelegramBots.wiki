The version lay-out is `Version x.y.z-LABEL (dd-mm-yyyy)`.

The version number is loosely based on [Semantic Versioning 2.0.0](https://semver.org/):

* x: MAJOR versions that breaks compatibility with older versions.
* y: MINOR versions that add functionality (without breaking backward compatibility).
* z: PATCH versions that kill bugs (without breaking backward compatibility).

The following labels are being used:

* `-ALPHA`: highly experimental
* `-BETA`: more polished and ready to be tested
* `-RELEASE`: stable and production ready

All components have their own versioning. So in theory it would be possible that bots have different major versions. When a ALPHA or BETA version is stable enough, the more stable label can be given. So it's possible to go from 1.0.  

## InstallTelegramBots.sh
| Version | Changes |
| --- | --- |
| 0.4.2-ALPHA (08-07-2018) | Fixed bug in progress numbers |
| 0.4.1-ALPHA (08-07-2018) | Moved cron part of script inside the `if /etc/TelegramBots/TelegramBots.conf` |
| 0.4.0-ALPHA (08-07-2018) | Added UpdateCron.sh<br>Cron now restarts during install |
| 0.3.1-ALPHA (08-07-2018) | Commented commands for non-existent bots out |
| 0.3.0-ALPHA (08-07-2018) | Implemented TelegramBots.conf in install script<br> Added TelegramLoginBot and TelegramOutageBot |
| 0.2.0-ALPHA (07-07-2018) | Added optional dedicated bot tokens and chat id's |
| 0.1.1-ALPHA (06-07-2018) | Fixed some bugs |
| 0.1.0-ALPHA (06-07-2018) | Initial version |

## TelegramBots.conf
| Version | Changes |
| --- | --- |
| 0.2.0-ALPHA (10-07-2018) | Add variables for auto update and major version<br>Changed the default setting of Cron_TelegramMetricsBot to weekly instead of daily<br>Removed license text |
| 0.1.2-ALPHA (08-07-2018) | Changes reference to TelegramCronUpdate |
| 0.1.1-ALPHA (08-07-2018) | Added text about UpdateCron.sh |
| 0.1.0-ALPHA (08-07-2018) | Initial version |

## TelegramMetricsBot
| Version | Changes |
| --- | --- |
| 0.4.0-ALPHA (10-07-2018) | Added arguments for help, version and cli<br>Made variables more consistent |
| 0.3.2-ALPHA (08-07-2018) | Fixed wrong variable in Payload_Metrics |
| 0.3.1-ALPHA (08-07-2018) | Fixed bug in variables |
| 0.3.0-ALPHA (08-07-2018) | Implemented TelegramBots.conf |
| 0.2.0-ALPHA (07-07-2018) | Removed TelegramUpdateBot functionality |
| 0.1.1/3-ALPHA (07-07-2018) | Fixed a lot of bugs |
| 0.1.0-ALPHA (06-07-2018) | Initial version |

## TelegramUpdateBot
| Version | Changes |
| --- | --- |
| 0.3.0-ALPHA (10-07-2018) | Added arguments for help, version and cli<br>Made variables more consistent |
| 0.2.1-ALPHA (08-07-2018) | Fixed bug in variables |
| 0.2.0-ALPHA (08-07-2018) | Implemented TelegramBots.conf |
| 0.1.1/6-ALPHA (07-07-2018) | Fixed a lot of bugs |
| 0.1.0-ALPHA (07-07-2018) | Initial version |

## TelegramLoginBot
| Version | Changes |
| --- | --- |

## TelegramOutageBot
| Version | Changes |
| --- | --- |

## TelegramBotsUpdate.sh
| Version | Changes |
| --- | --- |
| 0.3.0-ALPHA (10-07-2018) | Changed name to TelegramBotsUpdate |
| 0.2.0-ALPHA (08-07-2018) | Changed name to TelegramCronUpdates |
| 0.1.0-ALPHA (08-07-2018) | Initial version |

## UninstallTelegramBots.sh
| Version | Changes |
| --- | --- |
| 0.1.0-ALPHA (08-07-2018) | Initial version |
