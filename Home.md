Implementation To-dos
=====================

To-dos for implementation of the volunteering tool for the OSDS.

Domain name
-----------

[Create a CNAME DNS record](https://ca.godaddy.com/help/add-a-cname-record-19236) for the desired address of the volunteering tool, e.g. `volunteer.swingottawa.ca`, pointing to `schlachter.ca`. This means that `volunteer.swingottawa.ca` will point to the same IP address as `schlachter.ca`.

On my side, my web server will server the volunteering tool to clients asking for the corresponding domain. I’ll also need to change the redirects for the various login services to point to the appropriate domain.

Email
-----

Currently the tools sends email from my personal address. It’ll need to be configured to use the OSDS volunteering email address.

Users
-----

Admins will need to be added, which can be done as soon as they sign up for a shift (which they can then cancel), in Exec Tools under "Manage Admins".

Features to restrict which volunteering shifts new users can sign up for (in progress, see issues [#23](https://github.com/davidschlachter/dance-volunteering/issues/23), [#31](https://github.com/davidschlachter/dance-volunteering/issues/31), [#32](https://github.com/davidschlachter/dance-volunteering/issues/32), and [#33](https://github.com/davidschlachter/dance-volunteering/issues/33)) should be on hold for a couple weeks so the system can establish who new users are.