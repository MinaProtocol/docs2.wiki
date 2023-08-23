The docs build process relies on scripts, including:

Name: 
`update-sidebars-snarkyjs-api.js`

Usage: 
`node scripts/update-sidebars-snarkyjs-api.js`

Intent: 
This script is intended to be run _after_ a new copy of the SnarkyJS API docs is generated and placed into the project. The script examines the API reference directories and updates the sidebar with the latest entries.