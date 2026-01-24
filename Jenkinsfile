pipeline {
	agent any 
	   parameters {
              choice choices: ['DEV', 'QA', 'UAT'], name: 'ENVIRONMENT'
           }
		triggers {
  			pollSCM '* * * * *'
		}


	stages {
	    stage('Checkout') {
	        steps {
			checkout scm			       
		      }}
		stage('Build') {
	           steps {
			  sh 'mvn install'
	                 }}
		stage('Deployment'){
		   steps {
			script {
			 if ( env.ENVIRONMENT == 'QA' ){
        	sh 'cp target/PIPELINE.war /home/swapnil/Documents/DevOps-Software/apache-tomcat-11.0.6/webapps'
        	echo "deployment has been COMPLETED on QA!"
			 }
			else ( env.ENVIRONMENT == 'UAT' ){
    		sh 'cp target/PIPELINE.war /home/swapnil/Documents/DevOps-Software/apache-tomcat-11.0.6/webapps'
    		echo "deployment has been done on UAT!"
			}		
}}}	
}}
