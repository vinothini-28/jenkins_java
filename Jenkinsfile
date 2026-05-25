pipeline {

    agent any

    environment {
        APP_NAME = 'jenkins-demo'
    }

    stages {

        stage('Initialize') {
            steps {
                bat 'echo Initializing Pipeline'
                bat 'echo Workspace Location:'
                bat 'cd'
            }
        }

        stage('Branch Information') {
            steps {
                bat 'echo Current Branch Build Running'
            }
        }

        stage('Build') {
            steps {
                bat 'echo Building Application'
                bat 'dir'
            }
        }

        stage('Test') {
            steps {
                bat 'echo Running Test Cases'
            }
        }

        stage('Deploy to DEV') {

            when {
                branch 'develop'
            }

            steps {
                bat 'echo Deploying to DEV Environment'
            }
        }

        stage('Deploy to QA') {

            when {
                branch 'qa'
            }

            steps {
                bat 'echo Deploying to QA Environment'
            }
        }

        stage('Deploy to Production') {

            when {
                branch 'main'
            }

            steps {
                bat 'echo Deploying to PRODUCTION Environment'
            }
        }
    }

    post {

        always {
            bat 'echo Pipeline Execution Completed'
        }

        success {
            bat 'echo BUILD SUCCESS'
        }

        failure {
            bat 'echo BUILD FAILED'
        }
    }
}
