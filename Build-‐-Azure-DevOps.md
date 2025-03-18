```
trigger:
 - main

pool:
  vmImage: 'windows-latest'

variables:
  solution: '**/*.sln'
  buildPlatform: 'Any CPU'
  buildConfiguration: 'Debug'
  azure_Subscription: 'Aerish-QA-Connection' # DevOps project > Project Settings > Service connections > (new or existing service connection)
  azure_ResourceGroupName: 'Aerish-QA' # Resource group name
  db_ServerName: ''
  db_ConnectionString: ''
  db_ApiDeploy: 'Database Migration (QA Slot: Deploy)' # Service Connection

stages:
- stage: Build
  jobs:
  - job: Build
    steps:

    - task: DotNetCoreCLI@2
      displayName: Restore Packages
      inputs:
        command: 'restore'
        projects: '**/*.csproj'
        feedsToUse: config
        nugetConfigPath: 'nuget.config'

    - task: DotNetCoreCLI@2
      displayName: Publish Projects
      inputs:
        command: publish
        publishWebProjects: false
        projects: '**/*.csproj'
        arguments: --configuration $(buildConfiguration) --output $(Build.ArtifactStagingDirectory)
        zipAfterPublish: False

    - task: CmdLine@2
      enabled: False
      displayName: Execute Post-Build Batch File
      inputs:
        script: |
          echo $(Build.ArtifactStagingDirectory)\Aerish.Reports\postbuild.bat
          call $(Build.ArtifactStagingDirectory)\Aerish.Reports\postbuild.bat "$(Build.ArtifactStagingDirectory)\Aerish.Reports\"
        
    - task: ArchiveFiles@2
      displayName: Archive Admin
      inputs:
        rootFolderOrFile: '$(Build.ArtifactStagingDirectory)\Aerish.Admin\'
        includeRootFolder: false
        archiveType: 'zip'
        archiveFile: '$(Build.ArtifactStagingDirectory)\publish\Aerish.Admin.zip'
        replaceExistingArchive: true
    
    - task: ArchiveFiles@2
      displayName: Archive EPortal
      inputs:
        rootFolderOrFile: '$(Build.ArtifactStagingDirectory)\Aerish.EPortal\'
        includeRootFolder: false
        archiveType: 'zip'
        archiveFile: '$(Build.ArtifactStagingDirectory)\publish\Aerish.EPortal.zip'

    - task: ArchiveFiles@2
      displayName: Archive API
      inputs:
        rootFolderOrFile: '$(Build.ArtifactStagingDirectory)\Aerish.API\'
        includeRootFolder: false
        archiveType: 'zip'
        archiveFile: '$(Build.ArtifactStagingDirectory)\publish\Aerish.API.zip'
      
    - task: ArchiveFiles@2
      displayName: Archive Reports
      inputs:
        rootFolderOrFile: '$(Build.ArtifactStagingDirectory)\Aerish.Reports\'
        includeRootFolder: false
        archiveType: 'zip'
        archiveFile: '$(Build.ArtifactStagingDirectory)\publish\Aerish.Reports.zip'

    - task: PublishBuildArtifacts@1
      displayName: Publish build artifacts
      inputs:
        PathtoPublish: '$(Build.ArtifactStagingDirectory)\publish\'
        ArtifactName: 'drop'
        publishLocation: 'Container'


- stage: Deploy
  jobs:
  - deployment: WebApplication
    environment: QA
    strategy:
      runOnce:
        deploy:
          steps:
          
          - task: AzureWebApp@1
            displayName: 'Deploy Api'
            inputs:
              azureSubscription: $(azure_Subscription)
              appType: 'webApp'
              appName: 'aerish-qa-l-api'
              deployToSlotOrASE: true
              resourceGroupName: $(azure_ResourceGroupName)
              slotName: 'production'
              package: '$(Pipeline.Workspace)/drop/Aerish.API.zip'
              deploymentMethod: 'auto'
              
          - task: AzureWebApp@1
            displayName: 'Deploy ReportsApi'
            inputs:
              azureSubscription: $(azure_Subscription)
              appType: 'webApp'
              appName: 'aerish-qa-l-reportsapi'
              deployToSlotOrASE: true
              resourceGroupName: $(azure_ResourceGroupName)
              slotName: 'production'
              package: '$(Pipeline.Workspace)/drop/Aerish.Reports.zip'
              deploymentMethod: 'auto'

          - task: AzureWebApp@1
            displayName: 'Deploy Admin'
            inputs:
              azureSubscription: $(azure_Subscription)
              appType: 'webApp'
              appName: 'aerish-qa-l-admin'
              deployToSlotOrASE: true
              resourceGroupName: $(azure_ResourceGroupName)
              slotName: 'production'
              package: '$(Pipeline.Workspace)/drop/Aerish.Admin.zip'
              deploymentMethod: 'auto'

          - task: AzureWebApp@1
            displayName: 'Deploy EPortal'
            inputs:
              azureSubscription: $(azure_Subscription)
              appType: 'webApp'
              appName: 'aerish-qa-l-eportal'
              deployToSlotOrASE: true
              resourceGroupName: $(azure_ResourceGroupName)
              slotName: 'production'
              package: '$(Pipeline.Workspace)/drop/Aerish.EPortal.zip'
              deploymentMethod: 'auto'

  - job: Database
    pool: server
    dependsOn: WebApplication
    steps:
    - task: InvokeRESTAPI@1
      displayName: 'Apply database migration'
      enabled: False
      inputs:
        connectionType: 'connectedServiceName'
        serviceConnection: '$(db_ApiDeploy)'
        method: 'GET'
        urlSuffix: 'Admin/ApplyDatabaseMigration'
        waitForCompletion: 'false'
```