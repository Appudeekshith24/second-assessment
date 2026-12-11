
pipeline {
    agent any

    tools {
        jdk 'jdk25'
        maven 'Maven_Home'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Fetching project from GitHub'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building Java project'
                bat 'mvn clean compile'
            }
        }

        stage('Test') {
            steps {
                echo 'Running Maven verification'
                bat 'mvn verify'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                echo 'Starting SonarQube analysis'
                withSonarQubeEnv('SonarQube-Local') {
                    bat 'mvn sonar:sonar'
                }
            }
        }
    }

    post {
        success {
            echo 'Build and SonarQube analysis completed!'
        }

        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}
