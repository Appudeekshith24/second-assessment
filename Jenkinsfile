
pipeline {
    agent any

    tools {
        jdk 'JDK25'
        maven 'Maven-3.10'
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
