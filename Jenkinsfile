pipeline {
    agent any
    tools {
        maven 'Maven'
    }

    environment {
        ACR_NAME       = "acrboardgame"
        ACR_LOGIN      = "acrboardgame.azurecr.io"
        IMAGE_NAME     = "boardgame"
        IMAGE_TAG      = "latest"
        RESOURCE_GROUP = "rg-test-boardgame"
        AKS_NAME       = "test-cluster"
        SONARQUBE_URL  = "http://sonarqube:9000"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout([$class: 'GitSCM', branches: [[name: '*/master']],
                userRemoteConfigs: [[url: 'https://github.com/ritik-intimetec/Boardgame-workshop.git',
                credentialsId: 'Github-PAT']]])
            }
        }

        stage('Code Analysis') {
            environment {
                scannerHome = tool 'sonarqube'
            }
            steps {
                script {
                    withSonarQubeEnv('sonarqube') {
                        withCredentials([string(credentialsId: 'sonarqube', variable: 'SONAR_TOKEN')]) {
                            sh """
                                mvn clean install sonar:sonar \
                                  -DskipTests \
                                  -Dsonar.projectKey=$SONARQUBE_PROJECT_KEY \
                                  -Dsonar.projectName="Boardgame Project" \
                                  -Dsonar.projectVersion=${BUILD_NUMBER} \
                                  -Dsonar.sources=src/main/java \
                                  -Dsonar.login=$SONAR_TOKEN \
                                  -Dsonar.host.url=$SONARQUBE_URL
                            """
                        }
                    }
                }
            }
        }

        stage("Quality Gate") {
            steps {
                timeout(time: 2, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Build with Maven') {
            steps {
                sh 'mvn clean package -Dmaven.compiler.plugin.version=3.13.0 -DskipTests'
            }
        }

        stage('Docker Build & Push') {
            steps {
                sh """
                    docker build -t $ACR_LOGIN/$IMAGE_NAME:$BUILD_NUMBER .
                    az acr login --name $ACR_NAME
                    docker push $ACR_LOGIN/$IMAGE_NAME:$BUILD_NUMBER
                """
            }
        }

        stage('Trivy Scan') {
    steps {
        sh '''
            # Run Trivy scan
            trivy image --format json --output trivy-report-$BUILD_NUMBER.json $ACR_LOGIN/$IMAGE_NAME:$BUILD_NUMBER
        '''
    }
}


        stage('Convert report to CSV') {
            steps {
                sh '''
                   jq -r '.Results[]?.Vulnerabilities[]? | [
                        .VulnerabilityID,
                        .PkgName,
                        .InstalledVersion,
                        .FixedVersion,
                        .Severity,
                        .Title
                    ] | @csv' trivy-report-$BUILD_NUMBER.json > trivy-report-$BUILD_NUMBER.csv
                '''
            }
            post {
                success {
                    emailext (
                        subject: "Trivy Scan Report - Build #${BUILD_NUMBER}",
                        body: "Attached is the Trivy vulnerability scan report for build #${BUILD_NUMBER}.",
                        to: "ritiksharma5198@gmail.com",
                        attachmentsPattern: "trivy-report-${BUILD_NUMBER}.csv"
                    )
                }
            }
        }

        stage('Deploy to AKS') {
            steps {
                script {
                    sh """
                        az aks get-credentials --resource-group $RESOURCE_GROUP --name $AKS_NAME --overwrite-existing
                        kubectl apply -f deployment-service.yaml --validate=false
                    """
                }
            }
        }
    }

    post {
        success {
            emailext(
                to: 'ritiksharma5198@gmail.com',
                subject: "Job '${env.JOB_NAME} [${env.BUILD_NUMBER}]' Succeeded",
                body: "The job '${env.JOB_NAME} [${env.BUILD_NUMBER}]' completed successfully.\n\nCheck console: ${env.BUILD_URL}"
            )
        }
        failure {
            emailext(
                to: 'ritiksharma5198@gmail.com',
                subject: "Job '${env.JOB_NAME} [${env.BUILD_NUMBER}]' Failed",
                body: "The job '${env.JOB_NAME} [${env.BUILD_NUMBER}]' has failed.\n\nCheck console: ${env.BUILD_URL}"
            )
        }
    }
}