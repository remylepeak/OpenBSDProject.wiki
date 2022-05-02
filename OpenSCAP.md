https://www.open-scap.org/getting-started/
https://static.open-scap.org/openscap-1.3/oscap_user_manual.html

su -

pkg_add -v openscap-scanner
oscap --version

pkg_add -v scap-security-guide
oscap info

$ oscap xccdf eval --datastream-id DS_ID --xccdf-id CREF --results-arf ARF_FILE SOURCE_DATA_STREAM_FILE
Where:

DS_ID is the ID of <ds:data-stream> element to be evaluated

XCCDF_ID is ID of the <ds:component-ref> element pointing to the desired XCCDF document

ARF_FILE is a file containing the scan results in a form of an SCAP result data stream

SOURCE_DATA_STREAM_FILE is the SCAP source data stream file


