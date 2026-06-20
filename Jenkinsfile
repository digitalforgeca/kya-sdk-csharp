pipeline {
    agent any

    environment {
        DOTNET_CLI_TELEMETRY_OPTOUT = '1'
        DOTNET_NOLOGO               = '1'
    }

    stages {
        stage('Restore') {
            steps {
                sh 'dotnet restore KyaSdk.sln'
            }
        }

        stage('Build') {
            steps {
                sh 'dotnet build KyaSdk.sln --no-restore --configuration Release'
            }
        }

        stage('Test') {
            steps {
                sh '''
                    dotnet test KyaSdk.sln \
                        --no-build \
                        --configuration Release \
                        --logger "trx;LogFileName=test-results.trx" \
                        --results-directory TestResults
                '''
            }
            post {
                always {
                    junit 'TestResults/*.trx'
                }
            }
        }

        stage('Pack') {
            when { branch 'main' }
            steps {
                sh 'dotnet pack src/Kya/Kya.csproj --no-build --configuration Release --output nupkgs'
            }
            post {
                success {
                    archiveArtifacts artifacts: 'nupkgs/*.nupkg', fingerprint: true
                }
            }
        }
    }

    post {
        always {
            cleanWs()
        }
    }
}
