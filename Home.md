Implementation To-dos
=====================

To-dos for implementation of the volunteering tool for the OSDS.

Hosting
-------
The whole app can be hosted in an [Amazon EC2 instance](https://aws.amazon.com/ec2/pricing/) for $5 – 10 dollars a month (and is [presently](http://ec2-52-2-107-49.compute-1.amazonaws.com)).


Domain name
-----------

Create a subdomain for the volunteering site (e.g. `volunteer.swingottawa.ca`), and direct traffic to the server hosting the tool. Since the Amazon EC2 instance is configured to have a static IP address (52.2.107.49), the subdomain would be a DNS A record pointing to the server’s IP ([GoDaddy instructions](https://ca.godaddy.com/help/add-a-subdomain-that-points-to-an-ip-address-4080)).

Once a subdomain has been set up, the login services (Facebook, Google, and Microsoft) need to be reconfigured for the new address.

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
