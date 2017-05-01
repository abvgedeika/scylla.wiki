[Job Link](http://jenkins.cloudius-systems.com/job/scylla-ami-perf-regression-gce/)

- [X] USE_LATEST_AMI_MASTER
	
***
Base version will use the latest AMI of master (can be changed between different runs)
OR	
- <input type="text" id="name" name="name"/>  
BASE_AMI	
	
		
	AMI id of the base version to install

OR	
 	BASE_AMI_VERSION	
		
	Uses AMI of released versions	
 	URLS	
	
		
	The URL to the requested rpms to test with.
(These rpms will replace the rpms of the base version and should be compatible with it).
for example: http://downloads.scylladb.com.s3.amazonaws.com/deb/ubuntu/dists/trusty/scylladb-1.7/multiverse/binary-amd64/scylla-server_1.7~rc1-0.20170320.87de77a-0ubuntu1_amd64.deb

OR	
 	JENKINS_PATH	
	
		
	A path to jenkins job artifacts directory or a specifc RPM to be used on top of the base version.
for example:
Specific rpms: /var/lib/jenkins/jobs/scylla-master-centos-rpm/builds/296/archive/scylla-tools-java/build/rpmbuild/RPMS/noarch/scylla-tools-666.development-20170321.93ffc67.el7.centos.noarch.rpm
All rpms in directory: /var/lib/jenkins/jobs/scylla-master-centos-rpm/builds/296/archive/scylla-tools-java/build/rpmbuild/RPMS/noarch/* 	
 	n_loaders	
	
		
 	instance_type_db	


