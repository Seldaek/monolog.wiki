This page lists third party packages implementing useful Monolog handlers, formatters or processors. See the docs for the list of [built-in ones](https://seldaek.github.io/monolog/doc/02-handlers-formatters-processors.html)

Not finding what you need here? Try [searching on Packagist.org](https://packagist.org/?query=monolog%20) before writing your own in case the author did not add it here.

# Handlers
- [**bayfrontmedia/monolog-pdo**](https://github.com/bayfrontmedia/monolog-pdo) Monolog handler used to write log files to a MySQL database using `PDO`.
- [**monolog-http/monolog-http**](https://github.com/monolog-http/monolog-http) A collection of handlers that use PSR-18 HTTP Client to send logs
- [**artack/monolog-jira-handler**](https://github.com/ARTACK/monolog-jira-handler) sends log records to a self hosted JIRA instance
- [**filips123/monolog-phpmailer**](https://github.com/filips123/MonologPHPMailer) sends log records to emails with [PHPMailer](https://github.com/PHPMailer/PHPMailer)
- [**inpsyde/logzio-monolog**](https://github.com/inpsyde/logzio-monolog) sends log records to [logz.io](https://logz.io/)
- [**tylercd100/monolog-sms**](https://github.com/tylercd100/monolog-sms) sends log records to SMS messaging services such as Plivo, Clickatell and Twilio
- [**nackjicholson/monolog-gitter-im**](https://github.com/nackjicholson/monolog-gitter-im) sends log records to the [gitter.im](https://gitter.im/) API.
- [**logentries/logentries-monolog-handler**](https://github.com/logentries/logentries-monolog-handler) sends log records to a [logentries.com](https://logentries.com/) account.
- [**mead-steve/mono-snag**](https://github.com/meadsteve/MonoSnag) sends log records to a [bugsnag](https://bugsnag.com/) account.
- [**bartlett/monolog-callbackfilterhandler**](https://github.com/llaville/monolog-callbackfilterhandler) handler wrapper that filters records based on a list of callback functions.
- [**waza-ari/monolog-mysql**](https://github.com/waza-ari/monolog-mysql) allows to store log messages in a MySQL Table
- [**bartlett/monolog-growlhandler**](https://github.com/llaville/monolog-growlhandler) handler that send notifications to Growl on Mac OS X and Windows
- [**yegortokmakov/monolog-fluentd**](https://github.com/yegortokmakov/monolog-fluentd) handler that send notifications to Fluentd / td-agent
- [**do3meli/monolog-cassandra**](https://github.com/do3meli/monolog-cassandra) Cassandra database handler based on the [DataStax PHP-Driver](https://github.com/datastax/php-driver) 
- [**understand/understand-monolog**](https://github.com/understand/understand-monolog) sends log records to the [Understand.io](http://www.understand.io/).
- [**bradmkjr/monolog-wordpress**](https://github.com/bradmkjr/monolog-wordpress) allows to easily store log messages using WordPress $wpdb connection.
- [**mhcg/monolog-wp-cli**](https://github.com/mhcg/monolog-wp-cli) handler to support logging via WP-CLI command-line interface for WordPress.
- [**websoftwares/monolog-zmq-handler**](https://github.com/websoftwares/MonologZMQHandler) sends your logs over a [ZeroMQ (ØMQ)](http://zeromq.org/) socket.
- [**max13/monobullet**](https://github.com/max13/Monobullet) sends your logs over [Pushbullet](http://pushbullet.com/).
- [**maxbanton/cwh**](https://github.com/maxbanton/cwh) sends your logs to [Amazon CloudWatch Logs](http://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html)
- [**spazzmarticus/monolog-batchstreamhandler**](https://github.com/SpazzMarticus/monolog-batchstreamhandler) pushes a batch of records to a stream **at once**. Also allows enveloping them with head and foot lines.
- [**femtopixel/monolog-csvhandler**](https://github.com/femtopixel/monolog-csvhandler) sends your logs to CSV files.
- [**merorafael/telegram-handler**](https://github.com/merorafael/telegram-handler) sends log records to Telegram chats
- [**ide2/telegram-handler**](https://github.com/ide2/TelegramHandler) sends log records to Telegram chats
- [**kozlice/monolog-kafka**](https://github.com/kozlice/monolog-kafka) sends log records to Apache Kafka
- [**vbelozyorov/monolog-gearman-handler**](https://github.com/VBelozyorov/monolog-gearman-handler) sends log records to Gearman for asynchronous recording
- [**nvanheuverzwijn/monolog-logdna**](https://github.com/nvanheuverzwijn/monolog-logdna) sends log records to LogDNA
- [**viniciuswebdev/monolog-mattermost**](https://github.com/viniciuswebdev/monolog-mattermost) sends log records to Mattermost
- [**repejota/monolog-nats**](https://github.com/repejota/monolog-nats) sends log records to [NATS](https://nats.io)
- [**paragonie/monolog-quill**](https://github.com/paragonie/monolog-quill) Designed specifically for security event logging; pushes data to a Chronicle instance using the Quill library.
- [**shalvah/monolog-pusher**](https://github.com/shalvah/monolog-pusher) sends log messages to [Pusher Channels](https://pusher.com/channels)
- [**lefuturiste/monolog-discord-handler**](https://github.com/lefuturiste/monolog-discord-handler): Send logs to a [Discord](https://discordapp.com)'s webhook.
- [**karelwintersky/monolog-pdo-handler**](https://github.com/KarelWintersky/monolog-pdo-handler): Allows to store log messages in a MySQL Database via PDO handler.
- [**gmponos/monolog-slack**](https://github.com/gmponos/monolog-slack): A package for sending logs to Slack channels using webhooks.
- [**fluchi/mailgun-handler**](https://github.com/fluchi/mailgun-handler): A Monolog handler that emails using Mailgun API
- [**bgalati/monolog-sentry-handler**](https://github.com/B-Galati/monolog-sentry-handler): A Monolog handler for Sentry PHP SDK v2 with breadcrumbs support.
- [**netflie
/
monolog-stackdriver-handler**](https://github.com/netflie/monolog-stackdriver-handler): A Monolog handler for Google Stackdriver Logging service with batching option.
- [**cmdisp/monolog-microsoft-teams**](https://github.com/cmdisp/monolog-microsoft-teams): A Monolog handler for sending logs to a Microsoft Teams webhook.
- [**actived/microsoft-teams-notifier**](https://github.com/actived/microsoft-teams-notifier): A Monolog handler for sending logs to a Microsoft Teams webhook.
- [**itspire/monolog-loki**](https://github.com/itspire/monolog-loki): A Monolog handler for sending logs to Grafana Loki Instance.
- [**stanxdev/monolog-xmpp**](https://github.com/stanxdev/monolog-xmpp): Handler for sending logs via XMPP protocol (Jabber)
- [**logtail/monolog-logtail**](https://github.com/logtail/monolog-logtail): sends log records to [logtail.com](https://logtail.com).
- [**exileed/rocketchat-monolog**](https://github.com/exileed/rocketchat-monolog/): Handler for sending logs via RocketChat
- [**geangontijo/monolog-opensearch-handler**](https://github.com/geangontijo/monolog-opensearch-handler) A handler that send logs to opensearch
- [**open-telemetry/opentelemetry-logger-monolog**](https://github.com/open-telemetry/opentelemetry-php-contrib/tree/main/src/Logs/Monolog) A handler that send logs to OpenTelemetry
- [**noxdk/monolog-journal-handler**](https://github.com/noxdk/monolog-journal-handler) A handler that send logs to the systemd journal
- [**streply/streply-monolog**](https://github.com/streply/streply-monolog) A Monolog handler for Streply PHP SDK
- [**pablo1gustavo/monolog-seq**](https://github.com/Pablo1Gustavo/monolog-seq) A Monolog handler for Seq.

# Formatters

- [**bramus/monolog-colored-line-formatter**](https://github.com/bramus/monolog-colored-line-formatter) extends the LineFormatter and adds ANSI coloring capabilities.
- [**vube/monolog-splunk-formatter**](https://github.com/vube/monolog-splunk-formatter) extends LineFormatter and optimizes for Splunk log ingestion, specifically for context name=value data.
- [**lunatic666/monolog-bunyan-formatter**](https://github.com/Lunatic666/monolog-bunyan-formatter) formats your logs [bunyan style](https://github.com/trentm/node-bunyan)
- [**superbalist/monolog-google-cloud-json-formatter**](https://github.com/Superbalist/monolog-google-cloud-json-formatter) formats your logs for Google Cloud Logging.
- [**serendipity_hq/monolog_colorful_html_line_formatter**](https://github.com/Aerendir/MonologColorfulHtmlLineFormatter) formats the log as HTML with coloring but following a short one-line per record model like the LineFormatter.
- [**tatocaster/monolog-json-unicode-pretty-formatter**](
https://github.com/tatocaster/monolog-json-unicode-pretty-formatter) formats the log as PRETTY_PRINT JSON with unicode support and without escaping slashes. 
- [**gfaugere/monolog-colored-line**](https://github.com/gfaugere/monolog-colored-line) an alternative take on adding coloring capabilities, adding variables to control which parts of the line are  colored.
- [**mimmi20/monolog-streamformatter**](https://github.com/mimmi20/monolog-streamformatter) an alternative line formatter which uses a symfony console table to write out extra data.
- [**hamidrezaniazi/pecs**](https://github.com/hamidrezaniazi/pecs) facilitates the usage of ECS (Elastic Common Schema) within PHP applications. It simplifies the transformation of data layers into the standard ECS schema and includes a bundled Monolog formatter.

# Processors

- [**glopgar/monolog-timer-processor**](https://github.com/glopgar/monolog-timer-processor) allows to time fragments of code by adding timer info to the message contexts.
- [**jk/monolog-request-header-processor**](https://github.com/jk/monolog-request-header-processor) injects HTTP request headers into the log
- [**egeniq/monolog-gdpr**](https://github.com/egeniq/monolog-gdpr) will help in relation to the security requirements under GDPR. These processors will replace data with their SHA-1 equivalent, allowing you still to search logs

# Others
- [**staabm/phpstan-psr3**](https://github.com/staabm/phpstan-psr3) PHPStan extension for logging related warnings
- [**drupal/monolog**](https://www.drupal.org/project/monolog) Drupal logging adapter
- [**theorchard/monolog-cascade**](https://github.com/theorchard/monolog-cascade) lets you easily configure complex monolog handler sets using PHP arrays, yaml or json configs.
- [**bitrix-expert/monolog-adapter**](https://github.com/bitrix-expert/monolog-adapter) handler and formatter for Bitrix CMS.
- [**inpsyde/Wonolog**](https://github.com/inpsyde/Wonolog) Monolog-based logging package for WordPress.
- [**nikolaposa/monolog-factory**](https://github.com/nikolaposa/monolog-factory) - Factories that facilitate creation of Monolog logger objects. Suitable for using Monolog with container-interop.
- [**Pierre-Lannoy/wp-decalog**](https://github.com/Pierre-Lannoy/wp-decalog) - A WordPress plugin, based on Monolog, to capture, log and view events generated by a WordPress site or network.
- [**wshafer/psr11-monolog**](https://packagist.org/packages/wshafer/psr11-monolog) - PSR-11 factories for Monolog with support for channels.   Works with most PSR-11 container services.  Zend Expressive, Zend Framework, Slim supported.
- [**mimmi20/monolog-laminas-factory**](https://github.com/mimmi20/monolog-laminas-factory) - PSR-11 factories for Monolog to work with Laminas Log.