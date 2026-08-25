pipeline {
    agent {
        kubernetes {
            yaml """
apiVersion: v1
kind: Pod
metadata:
  labels:
    jenkins-agent: vprofile-ci
spec:
  containers:
  - name: maven
    image: maven:3.9.6-eclipse-temurin-11
    command: ['cat']
    tty: true
    resources:
      requests:
        memory: "256Mi"
        cpu: "100m"
      limits:
        memory: "1536Mi"
        cpu: "1000m"
    volumeMounts:
    - name: m2-cache
      mountPath: /root/.m2
  - name: kaniko
    image: gcr.io/kaniko-project/executor:debug
    command: ['cat']
    tty: true
    resources:
      requests:
        memory: "256Mi"
        cpu: "100m"
      limits:
        memory: "1024Mi"
        cpu: "1000m"
    volumeMounts:
    - name: docker-config
      mountPath: /kaniko/.docker
  - name: git-tools
    image: alpine/git:latest
    command: ['cat']
    tty: true
  volumes:
  - name: m2-cache
    hostPath:
      path: /tmp/m2-cache
      type: DirectoryOrCreate
  - name: docker-config
    secret:
      secretName: dockerhub-secret
      items:
      - key: .dockerconfigjson
        path: config.json
"""
        }
    }
    stages {
        stage('Checkout SCM') {
            steps {
                checkout scm
            }
        }
        
        stage('Test & Build WAR') {
            steps {
                container('maven') {
                    sh 'mvn clean package -DskipTests --batch-mode'
                }
            }
            post {
                success {
                    archiveArtifacts artifacts: 'target/*.war', allowEmptyArchive: false
                }
            }
        }
        
        stage('Build & Push Docker Image') {
            steps {
                container('kaniko') {
                    sh """
                    /kaniko/executor \\
                      --context=dir://\${WORKSPACE} \\
                      --dockerfile=Dockerfile \\
                      --destination=ahmed17793/vprofileapp:\${BUILD_NUMBER} \\
                      --destination=ahmed17793/vprofileapp:latest
                    """
                }
            }
        }

        stage('Update GitOps Repo') {
            steps {
                container('git-tools') {
                    withCredentials([usernamePassword(credentialsId: 'github-credentials', usernameVariable: 'GIT_USER', passwordVariable: 'GIT_TOKEN')]) {
                        sh """
                        git config --global user.email "jenkins@ci-cd.com"
                        git config --global user.name "jenkins-bot"

                        git clone https://\${GIT_USER}:\${GIT_TOKEN}@github.com/amabdelhameed12/vprofile-k8s-gitops.git gitops-repo
                        cd gitops-repo

                        sed -i "s|image: ahmed17793/vprofileapp:.*|image: ahmed17793/vprofileapp:\${BUILD_NUMBER}|g" deployment.yaml

                        git add deployment.yaml
                        git commit -m "chore(ci): update image tag to \${BUILD_NUMBER} [skip ci]"
                        git push origin main
                        """
                    }
                }
            }
        }
    }
    post {
        success {
            echo "CI & GitOps Push Completed Successfully!"
        }
        failure {
            echo "Pipeline Failed!"
        }
    }
}
