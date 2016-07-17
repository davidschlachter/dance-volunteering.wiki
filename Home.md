Implementation To-dos
=====================

To-dos for implementation of the volunteering tool for the OSDS.

Hosting
-------
For the database, I’d recommend [mLab’s MongoDB-as-a-service](https://mlab.com/plans/). Their free tier would be sufficient. (The database could also be hosted in an EC2 instance with the app.)

For the app, we could host it on an [Amazon EC2 instance](https://aws.amazon.com/ec2/pricing/) for $5 – 10 dollars a month (I could also host it at no charge).


Domain name
-----------

Create a subdomain for the volunteering site (e.g. `volunteer.swingottawa.ca`), and direct traffic to the server hosting the tool (e.g. [how to with Amazon EC2](http://docs.aws.amazon.com/gettingstarted/latest/swh/getting-started-configure-route53.html)). We’d point a CNAME record ([GoDaddy instructions](https://ca.godaddy.com/help/add-a-cname-record-19236)) to the server’s address.

Email
-----

Currently the tool sends email from my personal address. It’ll need to be configured to use the OSDS volunteering email address. If we use 2-Factor Authentication for the OSDS Gmail account, we need an app password specifically for the volunteering tool.

Note that we’ll start running into trouble if we have more than 250 people getting volunteering emails because of Gmail’s sending limits (but I have ideas to prevent this if we get there).

Website
-------
The volunteering tab on `swingottawa.ca` could either link directly to `volunteer.swingottawa.ca`, or it could keep the page with information and have a link to the volunteering tool (similar to how it is now). The spreadsheet could also be set to a blank page with some information and the new link (for those who have it bookmarked).

Users
-----

Admins will need to be added, which can be done as soon as they sign up for a shift (which they can then cancel), in Exec Tools under "Manage Admins".

Restricting new users to shifts with execs (in progress, see issue [#33](https://github.com/davidschlachter/dance-volunteering/issues/33)) should be on hold for a couple weeks so we can establish who new users are.

Still to-do
===========

I need to finish the code for new users, and make it so that the layout of the shifts can be easily edited by Execs (e.g. how many volunteers per shift, how many of them execs, can new users sign up for the shift, etc).

Configuration file
==================

All the setting for the app are kept in `config.js` — here’s the sample file [`config.js.sample`](https://github.com/davidschlachter/dance-volunteering/blob/master/config.js.sample) (with some added comments):

```javascript
// Paths and URLs for the app (for redirects)
var base_url = '/dance-volunteering';
var full_url = 'https://schlachter.ca' + base_url;
var full_path = '/var/www/schl/dance-volunteering';

var opt = {
  // Database connection URL, user name, password
  db: 'mongodb://127.0.0.1:27017/osdsvol',
  mongoose: {
    db: { native_parser: true },
    user: 'mongo_user',
    pass: 'mongo_passwd'
  },
  // The app URL is exported from here
  base_url: base_url,
  full_path: full_path,
  // For Facebook login
  facebook: {
    clientID: 'fb_clientid',
    clientSecret: 'fb_clientsecret',
    callbackURL: full_url + '/auth/facebook/callback'
  },
  // For Google login
  google: {
    clientID: 'g_clientid',
    clientSecret: 'g_clientsecret',
    callbackURL: full_url + '/auth/google/callback'
  },
  // For Windows Live login
  live: {
    clientID: 'live_clientid',
    clientSecret: 'live_clientsecret',
    callbackURL: full_url + '/auth/live/callback'
  },
  // For sending email
  email: {
    user: 'user%40gmail.com',
    pass: 'app_password',
    server: 'smtp.gmail.com',
    name: "OSDS Volunteers" // Name for the 'From' field
  },
  // For security of user’s sessions (should be long and random)
  sessionsecret: 'secret'
};

module.exports.opt = opt;
```