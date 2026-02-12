pipeline {
    agent any

    tools {
        maven 'Maven'
    }

    environment {
        SSH_CRED_ID = "ec2-user"
        TOMCAT_USER = "ec2-user"
        TOMCAT_HOST = "YOUR_TOMCAT_EC2_IP"
        TOMCAT_HOME = "/home/ec2-user/apache-tomcat-10.1.35"
        APP_NAME    = "java-app"

        TOMCAT_WEBAPPS = "${TOMCAT_HOME}/webapps"
        TOMCAT_BIN     = "${TOMCAT_HOME}/bin"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh '''
                  mvn clean package -DskipTests
                  ls -lh target/*.war
                '''
            }
        }

        stage('Rename WAR') {
            steps {
                sh '''
                  cp target/*.war target/${APP_NAME}.war
                '''
            }
        }

        stage('Deploy to Tomcat') {
            steps {
                sshagent(credentials: [env.SSH_CRED_ID]) {
                    sh '''
                      scp -o StrictHostKeyChecking=no target/${APP_NAME}.war                       ${TOMCAT_USER}@${TOMCAT_HOST}:${TOMCAT_WEBAPPS}/
                    '''
                }
            }
        }

        stage('Restart Tomcat') {
            steps {
                sshagent(credentials: [env.SSH_CRED_ID]) {
                    sh '''
                      ssh -o StrictHostKeyChecking=no ${TOMCAT_USER}@${TOMCAT_HOST} '
                        ${TOMCAT_BIN}/shutdown.sh || true
                        sleep 5
                        rm -rf ${TOMCAT_WEBAPPS}/${APP_NAME}
                        ${TOMCAT_BIN}/startup.sh
                      '
                    '''
                }
            }
        }
    }

    post {
        success {
            echo "Deployment successful"
        }
        failure {
            echo "Deployment failed"
        }
        always {
            cleanWs()
        }
    }
}
