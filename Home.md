Implementation To-dos
=====================

To-dos for implementation of the volunteering tool for the OSDS.

Domain name
-----------

[Create a CNAME DNS record](https://ca.godaddy.com/help/add-a-cname-record-19236) for the desired address of the volunteering tool, e.g. `volunteer.swingottawa.ca`, pointing to `schlachter.ca` (i.e. `volunteer.swingottawa.ca` will point to the same IP address as `schlachter.ca`).

On my side, the web server will server the volunteering tool to clients asking for the corresponding domain. I’ll need to change the redirects for the various login services to point to the new address, and get a certificate for the new address for HTTPS.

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