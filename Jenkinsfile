pipeline {
    agent any

    tools {
        jdk 'jdk17'
    }

    environment {
        TOMCAT_WEBAPPS = "/var/lib/tomcat9/webapps"
    }

    stages {

        stage('Checkout') {
            steps {
                git 'https://github.com/your-username/java-webapp-demo.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                echo "Deploying WAR file..."
                sudo cp target/webapp.war $TOMCAT_WEBAPPS/
                '''
            }
        }
    }
}
