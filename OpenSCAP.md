## Description


Download and configure OpenSCAP for vulnerability scanning and compliance.


***

### Step 1
The first step is to add the OpenSCAP package

su -

pkg_add -v openscap-scanner

oscap --version


***

### Step 2
Oscap does not provide security policies on its own; these will be obtained from a separate package that must also be installed. 

pkg_add -v scap-security-guide

oscap info


***

### Step 3
After the previous steps are complete, one must chose which policy should be selected. This is because each security policy can have multiple profiles, which all can select different rules and use different values when completing the scan. 

oscap info /usr/share/xml/scap/ssg/content/ssg-openbsd-ds.xml

For the purpose of explaining, **xccdf_org.ssgproject.content_profile_rht-ccp**, will be the selected profile. Feel free to select other profiles.


***

### Step 4
The next step will conclude with using the oscap scanner to perform a vulnerability scan, otherwise known as an evaluation. This command will take a few minutes to run, however, once this is complete one will find the results saved and available for review in the current working directory. 

oscap xccdf eval \
 --profile xccdf_org.ssgproject.content_profile_rht-ccp \
 --results-arf arf.xml \
 --report report.html \
 /usr/share/xml/scap/ssg/content/ssg-openbsd-ds.xml

--profile chooses the profile

--results-arf tells oscap that we want the results stored

--report will request that oscap also generates an HTML report


***
