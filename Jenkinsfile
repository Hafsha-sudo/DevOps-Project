
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Getting source code from GitHub'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building Java application using Maven'
                bat 'mvn -f java-app/devops-website/pom.xml clean package'
            }
        }

        stage('Verify') {
            steps {
                echo 'Checking generated JAR file'
                bat 'dir java-app\\devops-website\\target\\*.jar'
            }
        }
    }
}
