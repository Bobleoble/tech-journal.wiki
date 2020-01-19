## AD Forest
* The Active Directory Forest is basically a house for the information used for the Active Directory.  It contains all the users and computers, policies, etc.  It's basically just a spot for all the information to go.
## Manual Windows Updates
* I know what Manual Windows Updates are.  However, I assume there is a reason we use Manual rather than automatic.  This is likely due to an unexpected update occurring.  If that were to happen, it might hurt the way the network is configured and cause irreparable damage.
## PTR Record
* The best way to describe a PTR record would be like a contact in your phone.  Each name corresponds to a phone number.  PTR Records have each hostname on the domain registered to their corresponding IP.  This way if you run _ping wk01-felix_, it actually runs _ping 10.0.5.100_ under the hood.