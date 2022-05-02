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
After the previous steps are complete, one 

oscap xccdf eval --datastream-id DS_ID --xccdf-id CREF --results-arf ARF_FILE SOURCE_DATA_STREAM_FILE

Where:

DS_ID is the ID of <ds:data-stream> element to be evaluated

XCCDF_ID is ID of the <ds:component-ref> element pointing to the desired XCCDF document

ARF_FILE is a file containing the scan results in a form of an SCAP result data stream

SOURCE_DATA_STREAM_FILE is the SCAP source data stream file


