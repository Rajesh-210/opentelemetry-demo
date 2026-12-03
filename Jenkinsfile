pipeline {
    agent any

    parameters {
        booleanParam(
            name: 'BUILD_ALL_SERVICES',
            defaultValue: false,
            description: 'Force build and deploy all microservices instead of only Git-changed services'
        )
    }

    environment {
        REGISTRY          = 'docker.io'
        REGISTRY_USER     = 'chilukurir'
        IMAGE_TAG         = "${env.GIT_COMMIT.take(7)}-${env.BUILD_NUMBER}"
        K8S_NAMESPACE     = 'otel-demo'
        HELM_RELEASE      = 'my-otel-demo'
        VALUES_FILE       = '/var/lib/jenkins/values-lite.yaml'

        REGISTRY_CREDS_ID = 'dockerhub-credentials'
        KUBECONFIG_CREDS  = 'k8s-prod-kubeconfig'

        ALL_SERVICES      = 'accounting ad cart checkout currency email flagd-ui fraud-detection frontend frontend-proxy image-provider load-generator payment product-catalog quote recommendation shipping'
    }

    options {
        buildDiscarder(logRotator(numToKeepStr: '5'))
        timeout(time: 45, unit: 'MINUTES')
        disableConcurrentBuilds()
    }

    stages {
        stage('1. Checkout & Secret Scan') {
            steps {
                checkout scm
                sh 'gitleaks detect --source . --log-opts="-n 1" --verbose --redact --exit-code 1'
            }
        }

        stage('2. Detect Changed Microservices') {
            steps {
                script {
                    env.TARGET_SERVICES = ""
                    if (params.BUILD_ALL_SERVICES) {
                        env.TARGET_SERVICES = env.ALL_SERVICES
                    } else {
                        def changedFiles = sh(
                            script: "git diff --name-only HEAD~1 HEAD || true",
                            returnStdout: true
                        ).trim()

                        def detected = []
                        env.ALL_SERVICES.split(' ').each { svc ->
                            if (changedFiles.contains("src/${svc}/")) {
                                detected.add(svc)
                            }
                        }
                        env.TARGET_SERVICES = detected.join(' ')
                    }
                    echo "Services queued for build: ${env.TARGET_SERVICES ?: 'NONE (Baseline/Config deploy)'}"
                }
            }
        }

        stage('3. Build & Trivy Scan Changed Images') {
            when {
                expression { return env.TARGET_SERVICES?.trim() }
            }
            steps {
                script {
                    def services = env.TARGET_SERVICES.split(' ')
                    services.each { svc ->
                        def imageName = "${REGISTRY}/${REGISTRY_USER}/otel-demo-${svc}:${IMAGE_TAG}"
                        def dockerfilePath = (svc == 'cart') ? "src/cart/src/Dockerfile" : "src/${svc}/Dockerfile"
                        
                            sh """#!/bin/bash
                            set -e

                            # Strip inline comments & empty lines into a clean temp env file
                            sed -e 's/[[:space:]]*#.*//' -e '/^[[:space:]]*\$/d' .env > /tmp/clean.env

                            # Export all variables into Bash so nested references expand
                            set -a
                            source /tmp/clean.env
                            set +a

                            # Build --build-arg flags safely
                            BUILD_ARGS=""
                            while IFS='=' read -r key _; do
                                if [[ -n "\$key" ]]; then
                                    BUILD_ARGS="\$BUILD_ARGS --build-arg \$key=\${!key}"
                                fi
                            done < /tmp/clean.env

                            docker build \$BUILD_ARGS -f ${dockerfilePath} -t ${imageName} .
                            # 1. Strict gate: fail build on any fixable CRITICAL vulnerability in app dependencies (JAR, npm, pip, Go, Ruby, etc.)
                            trivy image --exit-code 1 --vuln-type library --ignore-unfixed --ignorefile .trivyignore --severity CRITICAL --no-progress --skip-version-check ${imageName}

                            # 2. Audit report: log OS base image CVEs without blocking on unfixed upstream distro packages
                            trivy image --exit-code 0 --vuln-type os --ignore-unfixed --severity CRITICAL --no-progress --skip-version-check ${imageName}

                        """
                    }
                }
            }
        }

        stage('4. Push Verified Images to Registry') {
            when {
                expression { return env.TARGET_SERVICES?.trim() }
            }
            steps {
                withCredentials([usernamePassword(
                    credentialsId: "${REGISTRY_CREDS_ID}",
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    script {
                        sh 'echo "$DOCKER_PASS" | docker login ${REGISTRY} -u "$DOCKER_USER" --password-stdin'
                        env.TARGET_SERVICES.split(' ').each { svc ->
                            def imageName = "${REGISTRY}/${REGISTRY_USER}/otel-demo-${svc}:${IMAGE_TAG}"
                            sh "docker push ${imageName}"
                        }
                    }
                }
            }
        }

        stage('5. Deploy to Kubernetes via Helm') {
            environment {
                KUBECONFIG = '/var/lib/jenkins/k8s-prod-kubeconfig.yaml'
            }
            steps {
                    script {
                        def helmSetFlags = ""
                        if (env.TARGET_SERVICES?.trim()) {
                            env.TARGET_SERVICES.split(' ').each { svc ->
                               if (svc != 'flagd-ui' && svc != 'load-generator') {
                                   overrideYaml += "  ${svc}:\n    imageOverride:\n      repository: ${REGISTRY}/${REGISTRY_USER}/otel-demo-${svc}\n      tag: ${IMAGE_TAG}\n"
                               }  
                            }
                        }
                        
                        writeFile file: 'image-overrides.yaml', text: overrideYaml
                        sh """
                            helm repo add open-telemetry https://open-telemetry.github.io/opentelemetry-helm-charts
                            helm repo update

                            kubectl create namespace ${K8S_NAMESPACE} --dry-run=client -o yaml | kubectl apply -f -

                            helm upgrade --install ${HELM_RELEASE} open-telemetry/opentelemetry-demo \
                                --namespace ${K8S_NAMESPACE} \
                                -f ${VALUES_FILE} \
                                -f image-overrides.yaml \
                                --wait --timeout 10m
                        """
                    }
                
            }
        }
    }

    post {
        always {
            sh 'docker logout ${REGISTRY} || true'
            sh 'docker image prune -f || true'
        }
        success {
            echo "OpenTelemetry Astronomy Shop deployed to namespace '${K8S_NAMESPACE}'!"
        }
    }
}
