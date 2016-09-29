This page is a summary of security measures used for the volunteering tool and its hosting in the Amazon Cloud. Most of the measures described apply to the particular set-up in the Amazon cloud, rather than the specific security features in the actual app.

## Amazon account
The EC2 instance is controllable from my Amazon account, which is protected with a strong, unique password and a difficult-to-guess email address (to prevent wild attacks [such as this one](http://www.wired.com/2012/08/apple-amazon-mat-honan-hacking/)), as well as using [two-factor authentication](https://www.amazon.com/gp/help/customer/display.html?nodeId=201596330). Additionally, alerts are set if the billing for the instance exceeds $20 in a month, which can [signal a compromised machine](https://stnly.com/ec2-hacked/).

## Ubuntu system software on the instance
The instance runs Ubuntu 14.04 LTS, which will be [supported by Canonical until 2018](http://www.ubuntu.com/info/release-end-of-life) with security updates. The machine is automatically updated each day with security updates using the [`unattended-upgrades` package](https://help.ubuntu.com/community/AutomaticSecurityUpdates), and the machine automatically reboots if required. Additionally, I subscribe to the [`ubuntu-security-announce` mailing list](https://lists.ubuntu.com/mailman/listinfo/ubuntu-security-announce), so I am often notified minutes after a patch is released in case urgent action is required. The firewall is configured to only accept connections on ports 22 (SSH), 80 (HTTP), and 443 (HTTPS).

When support for Ubuntu 14.04 LTS ends in 2018, upgrading to Ubuntu 16.04 LTS will be easy since my development machine with the beta version of the tool already runs it (i.e. this is already tested).

## Connecting to the instance
For administration, the instance is connected to over an encrypted connection using [SSH](https://en.wikipedia.org/wiki/Secure_Shell). For extra security, only logins using [SSH keys](http://security.stackexchange.com/questions/3887/is-using-a-public-key-for-logging-in-to-ssh-any-better-than-saving-a-password) (rather than passwords) are permitted. The keys are stored encrypted. Additionally, to protect against loss of a key, login also requires [two-factor authentication](https://www.digitalocean.com/community/tutorials/how-to-set-up-multi-factor-authentication-for-ssh-on-ubuntu-14-04). Brute force attacks on the server are also prevented by [fail2ban](http://www.fail2ban.org/wiki/index.php/Main_Page).

## Database
The database is set to [require authentication](https://docs.mongodb.com/v3.0/tutorial/enable-authentication/) and only accept connections [from the instance itself](https://www.compose.com/articles/lock-your-mongodb-dont-be-too-open-for-business/) (as opposed to being accessible to the internet). To protect against database corruption, the database is [backed up automatically](https://gist.github.com/davidschlachter/05bbfcfa67c2f2ce8dfc435fbcda1d10) by a dedicated system user. The latest stable version of [MongoDB](https://www.mongodb.com) is automatically updated on the server.

## Application security
The application runs in nodejs v4 (LTS), which will receive security updates [until 2018](https://github.com/nodejs/LTS). [Dependencies loaded by the app](https://github.com/davidschlachter/dance-volunteering/blob/master/package.json) are [checked nightly](https://nodesecurity.io/orgs/david-schlachter/projects/d3350bab-db4e-4917-bd21-9363c5765fa3#nightly) against known vulnerabilities by the [Node Security Platform](https://nodesecurity.io), and updated if required.

The app itself is designed to require minimal information from the user, and designed not to trust this information. For example, to volunteer for a shift, the user sends only the ID of the desired shift as a POST request. The app then verifies:

* (server-side) if the user is logged in
* if the CSRF token is valid
* if the object ID is in a valid format
* if shifts are open for this week
* if the user already has a shift this week (if so, switch shifts rather than getting a second shift)
* if there is a spot available in the desired shift
* if the user is a newUser and whether a newUser can volunteer for this shift
* if the desired shift is actually for this Friday

if all these conditions are satisfied, the user is permitted to volunteer for the shift. If not, the user is redirected to the home page and the server logs the error. Likewise, all other functions attempt to check all possible conditions based on the information accepted from the user. Details are in the [`controllers`](https://github.com/davidschlachter/dance-volunteering/tree/master/controllers), and can be tested using software such as [Postman](https://www.getpostman.com) to manipulate the data sent to the server.

All input that is displayed on the page (user names, email addresses, template fields) is validated to prevent code injection attacks, particularly using the [html-entities](https://www.npmjs.com/package/html-entities) library. An automatic vulnerability scanner ([wapiti](http://wapiti.sourceforge.net)) has been run against the tool for additional auditing. A strict [Content Security Policy](https://www.html5rocks.com/en/tutorials/security/content-security-policy/) is an additional safeguard that only permits white-listed scripts to run.

Information is transmitted over HTTPS, using automatically renewed certificates from [Let’s Encrypt](https://letsencrypt.org). This protects against session hijacking and accidental disclosure of personal information. This is pending creation of a subdomain for the tool, since Let's Encrypt will not issue certificates for ec2 hostnames (see [issue #47](https://github.com/davidschlachter/dance-volunteering/issues/47)).

On the instance, the app is run by a dedicated user with limited privileges. For protection against application crashes, [`pm2`](http://pm2.keymetrics.io) restarts the app should it crash, and logs the error for debugging purposes. `pm2` also restarts the app when the instance is restarted (e.g. for installing updates). `fail2ban` is also used to monitor the app's logs, to block automatic attacks (typically against web frameworks that are not installed, such as PHP).