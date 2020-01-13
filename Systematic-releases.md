To create systematic release based on official Hapi FHIR release:
* Create release branch from relevant tag if it does not already exist (e.g. release_3_7_SSE from tag v3.7.0)
* Fork ColumnaCura/hapi-fhir to you own repo (owned by user created with Systematic mail, you can add this user as colaborator on ColumnaCura/hapi-fhir) 
* Create fix branch from release branch (e.g. CURA-40203-fixperformanceissue from release_3_7_SSE) in your own repo and make code changes on that branch
* Create pull request from fix branch in your repo to release branch in ColumnaCura/hapi-fhir (CURA-40203-fixperformanceissue to release_3_7_SSE)
* Have some other Systematic user review pull request to release branch on ColumnaCura/hapi-fhir 
* Create pull request from fix branch to master in jamesagnew/hapi-fhir and wait until this has been merged
* Merge pull request to release branch on ColumnaCura/hapi-fhir
* Check out release branch on your repo and pull from ColumnaCura/hapi-fhir
* Update version in all pom.xml to e.g. 3.7.0-sse1-SNAPSHOT (replace Hapi FHIR version and bump sse number for each release)
* Ignore the test ca.uhn.fhir.util.VersionEnumTest#testCurrentVersionExists
* Make sure that hapi-fhir(root)/pom.xml contains:
		`<repository>
			<id>nexus</id>
			<url>http://nexus/content/repositories/CURA_3RD_PARTY/</url>
		</repository>`
in `<distributionManagement>` tag
* Run mvn install
* Run mvn deploy Upload build artifacts to http://nexus/content/repositories/CURA_3RD_PARTY/)
* Create a new tag for released version