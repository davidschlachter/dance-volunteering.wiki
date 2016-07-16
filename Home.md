Implementation To-dos
=====================

To-dos for implementation of the volunteering tool for the OSDS.

Hosting
-------
For the database, I’d recommend [mLab’s MongoDB-as-a-service](https://mlab.com/plans/). Their free tier would be sufficient. For the app, we could host it on an [Amazon EC2 instance](https://aws.amazon.com/ec2/pricing/) for $5 – 10 dollars a month (I could also host the app for free).


Domain name
-----------

Create a subdomain for the volunteering site (e.g. `volunteer.swingottawa.ca`), and direct traffic to the server hosting the tool (e.g. [how to with Amazon EC2](http://docs.aws.amazon.com/gettingstarted/latest/swh/getting-started-configure-route53.html)). We’d point a [CNAME record](https://ca.godaddy.com/help/add-a-cname-record-19236) to the EC2 instance’s address.

Email
-----

Currently the tools sends email from my personal address. It’ll need to be configured to use the OSDS volunteering email address. Note that we’ll start running into trouble if we have more than 250 people getting volunteering emails because of Gmail’s sending limits (but I have ideas to prevent this if we get there).

Website
-------
The volunteering tab on `swingottawa.ca` could either link directly to `volunteer.swingottawa.ca`, or it could keep the page with information and have a link to the volunteering tool (similar to how it is now). The spreadsheet could also be set to a blank page with some information and the new link (for those who have it bookmarked).

Users
-----

Admins will need to be added, which can be done as soon as they sign up for a shift (which they can then cancel), in Exec Tools under "Manage Admins".

Restricting new users to shifts with execs (in progress, see issue [#33](https://github.com/davidschlachter/dance-volunteering/issues/33)) should be on hold for a couple weeks so the system can establish who new users are.

Still to-do
===========

I need to finish the code for new users, and make it so that the format of the shifts can be edited.