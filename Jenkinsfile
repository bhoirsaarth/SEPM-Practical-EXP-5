pipeline {
    agent any

    tools {
        maven 'Maven'
    }

    stages {
        stage('Code Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/bhoirsaarth/SEPM-Practical-EXP-5.git'
            }
        }

        stage('Build') {
            steps {
                bat 'mvn clean package'
            }
        }

        stage('Test') {
            steps {
                bat 'mvn test'
            }
        }

        stage('Deploy') {
            steps {
                bat 'copy target\\*.war C:\\apache-tomcat-9.0.117\\webapps\\'
            }
        }
    }
}