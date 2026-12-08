
pipeline {
    agent any

    options {
        timestamps()
    }

    environment {
        APP_DIR = 'Downloads/htt/htt-test'
        DEPLOY_DIR = '/var/www/htt-designs'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                dir("${APP_DIR}") {
                    sh 'npm ci'
                }
            }
        }

        stage('Run Tests') {
            steps {
                dir("${APP_DIR}") {
                    sh 'npm test'
                }
            }
        }

        stage('Deploy Website') {
            steps {
                sh '''
                    set -e

                    test -f "$APP_DIR/index.html"

                    rsync -av --delete \
                      --include='index.html' \
                      --include='styles.css' \
                      --include='script.js' \
                      --include='assets/***' \
                      --exclude='*' \
                      "$APP_DIR/" "$DEPLOY_DIR/"

                    sudo /usr/sbin/nginx -t
                    sudo /usr/bin/systemctl reload nginx
                '''
            }
        }
    }

    post {
        success {
            echo 'HTT website deployed successfully!'
        }

        failure {
            echo 'Deployment failed. Check Jenkins Console Output.'
        }
    }
}
