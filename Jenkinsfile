pipeline {
  agent {
    kubernetes {
      yamlFile 'build-agent.yaml'
      defaultContainer 'maven'
      idleMinutes 1
    }

  }
  stages {
    stage('Build') {
      parallel {
        stage('Compile') {
          steps {
            container(name: 'maven') {
              sh 'mvn compile'
            }

          }
        }

      }
    }

stage('Static Analysis') {
    parallel {

        stage('Unit Tests') {
            steps {
                container('maven') {
                    sh 'mvn test'
                }
            }
        }

stage('SCA') {
    steps {
        container('maven') {
            catchError(buildResult: 'SUCCESS', stageResult: 'FAILURE') {
                withCredentials([
                    string(
                        credentialsId: 'nvd-api-key',
                        variable: 'NVD_API_KEY'
                    )
                ]) {
                    sh '''
                        mvn -B \
                          org.owasp:dependency-check-maven:13.1.0:check \
                          -DnvdApiKeyEnvironmentVariable=NVD_API_KEY \
                          -DnvdApiDelay=6000
                    '''
                }
            }
        }
    }
    post {
        always {
            archiveArtifacts(
                allowEmptyArchive: true,
                artifacts: 'target/dependency-check-report.html',
                fingerprint: true
            )
        }
    }
}

        stage('Generate SBOM') {
            steps {
                container('maven') {
                    sh '''
                        mvn -B \
                          org.cyclonedx:cyclonedx-maven-plugin:2.7.11:makeAggregateBom \
                          -DschemaVersion=1.4
                    '''
                }
            }
            post {
                success {
                    dependencyTrackPublisher(
                        projectName: 'sample-spring-app',
                        projectVersion: '0.0.1',
                        artifact: 'target/bom.xml',
                        autoCreateProjects: true,
                        synchronous: true
                    )

                    archiveArtifacts(
                        allowEmptyArchive: true,
                        artifacts: 'target/bom.xml',
                        fingerprint: true,
                        onlyIfSuccessful: true
                    )
                }
            }
        }

        stage('OSS License Checker') {
            steps {
                container('licensefinder') {
                    sh '''#!/bin/bash --login
                        ls -al
                        rvm use default
                        gem install license_finder
                        license_finder
                    '''
                }
            }
        }
    }
}

stage('Package') {
    parallel {
        stage('Create Jarfile') {
            steps {
                container('maven') {
                    sh 'mvn package -DskipTests'
                }
            }
        }
        stage('OCIImageBnP') {
            steps {
                container('kaniko') {
                    sh '''
                        /kaniko/executor \
                          -f $(pwd)/Dockerfile \
                          -c $(pwd) \
                          --cache=true \
                          --destination=docker.io/patrickabiaad/dso-demo:latest
                    '''
                }
            }
        }
    }
}

    stage('Deploy to Dev') {
      steps {
        sh 'echo done'
      }
    }

  }
}
