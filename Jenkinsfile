
pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                echo 'Building Java application'
                sh 'mvn clean package'
            }
        }

        stage('Archive WAR') {
            steps {
                archiveArtifacts artifacts: 'target/devops-demo.war',
                                 fingerprint: true
            }
        }

        stage('Deploy to Tomcat') {
            steps {
                echo 'Deploying application to Tomcat'
                sh '''
                    cp target/devops-demo.war /var/lib/tomcat10/webapps/devops-demo.war.new
                    mv /var/lib/tomcat10/webapps/devops-demo.war.new /var/lib/tomcat10/webapps/devops-demo.war
                '''
            }
        }
    }
}
