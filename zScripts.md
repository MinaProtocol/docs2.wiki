The docs build process relies on scripts, including:

Name: 
`update-sidebars-o1js-api.js`

Usage: 
`node scripts/update-sidebars-o1js-api.js`

Intent: 
This script is intended to be run _after_ a new copy of the o1js API docs is generated and placed into the project. The script will examine the API reference directories and update the sidebar with the latest entries.