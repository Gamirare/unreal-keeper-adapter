# Keeper Engine for Unreal Engine

Native plugin that keeps an Unreal project and Keeper Engine Data Storage on the same values.
Documentation and account: https://keeperengine.com

## Download
Go to Releases and take the zip that matches your engine version:
KeeperEngine-<version>-UE<engine>.zip, for example KeeperEngine-1.0.1-UE5.8.zip.
Supported: UE 5.8, Windows.

## Install
1. Unzip into <Project>/Plugins/KeeperEngine
2. Restart the editor, enable "Keeper Engine" in Edit → Plugins
3. Project Settings → Plugins → Keeper Engine (Runtime): set the Client API Key
   (issued per environment in Data Storage → API keys).
   Using Steam login? Set the Environment ID in the Authentication section too.

## Not on Unreal?
Everything under the plugin is plain HTTP. Any engine can use the REST API of each table.

## Reporting issues
Use Issues in this repo. Include engine version, plugin version and the editor log.
