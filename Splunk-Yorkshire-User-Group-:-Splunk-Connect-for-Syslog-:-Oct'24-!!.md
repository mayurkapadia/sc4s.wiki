# Demo

1. **SC4S Runtime Used**
    Podman ^ RHEL ec2 instance

2. **Configure Splunk**.
> > ***
> > Create the following default indexes that are used by SC4S:

> > * email
> > * epav
> > * fireeye
> > * gitops
> > * infraops
> > * netauth
> > * netdlp
> > * netdns
> > * netfw
> > * netids
> > * netops
> > * netwaf
> > * netproxy
> > * netipam
> > * oswinsec
> > * osnix
> > _metrics (Optional opt-in for SC4S operational metrics; ensure this is created as a metrics index)
> >***
> >Create a HEC token for SC4S. When filling out the form for the token, leave the “Selected Indexes” pane blank and specify that a lastChanceIndex be > > >created so that all data received by SC4S will have a target destination in Splunk.
> >***

3. **Configure OS and Podman**.

4. **Ingesting Data via SC4S**

4. **Podman Useful Commands**

* List Podman Container
     `podman ls`

* Exec into Podman Container
     `podman exec -it <<container id>> /bin/bash`

* Check Podman SC4S Logs
     `podman logs SC4S`

5. SC4S Useful Commands
