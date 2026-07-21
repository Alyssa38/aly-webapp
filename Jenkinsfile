pipeline {

    agent any

    environment {
        AZ_ACCOUNT = 'alystorageacc'
        AZ_SHARE = 'alyshare'
        STAGING_URL = 'http://alynginx7688.centralindia.azurecontainer.io'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Deploy to Staging') {
            steps {

                withCredentials([
                    string(credentialsId: 'azure-storage-key', variable: 'AZ_KEY')
                ]) {

                    sh '''
                    az storage file upload-batch \
                      --account-name "$AZ_ACCOUNT" \
                      --account-key "$AZ_KEY" \
                      --destination "$AZ_SHARE" \
                      --source . \
                      --pattern "*.html" \
                      --overwrite \
                      --no-progress
                    '''
                }
            }
        }

        stage('Test Staging Availability') {
            steps {
                sh '''
                curl -f $STAGING_URL
                '''
            }
        }

        stage('Validate Staging Content') {
            steps {

                script {

                    def content = sh(
                        script: "curl -s $STAGING_URL",
                        returnStdout: true
                    ).trim()

                    if (!content.contains("Hello")) {
                        error("Staging content validation failed")
                    }

                    echo "Staging validation passed"
                }
            }
        }

        stage('Deploy Production') {

            steps {

                sshagent(credentials: ['aly-aws']) {

                    sh '''
                    scp -o StrictHostKeyChecking=no *.html ubuntu@10.0.142.29:/var/www/html/

                    scp -o StrictHostKeyChecking=no *.html ubuntu@10.0.151.178:/var/www/html/
                    '''
                }
            }
        }
    }

    post {

        success {
            echo 'Deployment completed successfully'
        }

        failure {
            echo 'Pipeline failed. Production deployment blocked.'
        }
    }
}
