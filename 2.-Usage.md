# HTML 
To use in development (source) mode, download or clone the repository.

The root `index.html` file has the following lines in order to pull in the bootstrap icons that we use by default and a simple style sheet:

```
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.5.0/font/bootstrap-icons.css">
    <link rel="stylesheet" href="./public/css/styles.css">
```

Further down you should see a placeholder div in the body:

```
<div id="editor"></div>
```

There is also a placeholder for buttons to demonstrate previewing the cleaned content, downloading, uploading and clearing:

```
<div id="index-buttons"></div>
```

# Javascript

Next we have the javascript:

```
    <script type="module" charset="utf-8">

        import * as ARTE from '../src/js/ARTE.JS'

        // Define where the editor will appear
        const target = document.getElementById('editor')

        // Setup toolbar (groups)
        const toolbar = [
            [ ARTE.Blocks.H1, ARTE.Blocks.H2, ARTE.Blocks.H3, ARTE.Blocks.P, ARTE.Blocks.BQ],
            [ ARTE.Blocks.OL, ARTE.Blocks.UL],
            [ ARTE.Styles.B, ARTE.Styles.I, ARTE.Styles.U, ARTE.Colours.FOREGROUND, ARTE.Colours.BACKGROUND, ARTE.Styles.CLEAR],
            [ ARTE.Buffer.UNDO, ARTE.Buffer.REDO ],
            [ ARTE.Mentions.BUTTON, ARTE.Links.BUTTON, ARTE.Custom.BUTTON, ARTE.Comments.BUTTON],
            [ ARTE.Settings.BUTTON ]
        ]

        // Setup Mentions plugin with list of people
        ARTE.Mentions.setup(['David','William', 'Jenny','Sally', 'Sarah', 'Susan','Brian'])

        // Define editor options
        const options = {
            // Automatically number headings using outline numbering. Allowed values true or false   
            // If include the ARTE.Options.BUTTON in the toolbar then this value can be set by the user     
            headingNumbers: true, 
            // Styling theme
            // If include the ARTE.Options.BUTTON in the toolbar then this value can be set by the user   
            theme: 'theme-light',    
            // Number of Undo operations supported, max 10
            bufferSize: 10,
            // debugging flag, e.g. to output selection ranges
            debug: true,
            // Add default content from separate html file
            // The option will attempt to read in this file and 
            // override any value for the initial content specified 
            // by the second parameter when creating the editor instance
            defaultContent: 'default-content.html'
        }

        // Create editor and add to dom in target position
        const editor = new ARTE.Editor(target, '', toolbar, options)

        // Configure buttons
        const buttons = document.getElementById('index-buttons')

        // Configure preview button
        const preview = document.createElement('button')
        preview.innerHTML = `${ARTE.Icons.preview} Preview`
        preview.addEventListener('click', ()=>{
            let xml = editor.preview()
            // Insert line feed before all opening tags to make easier to read
            xml = xml.replace(/(<[^\/.]+?>)/gm, '\n$1')
            const drawer = new ARTE.Modal({
                type:'full-screen', 
                title:'Cleaned XML to be saved',
                html:`<textarea style="height:100%;width:100%;padding:2rem;" readonly>${xml}</textarea>`,
                buttons:{cancel:{label:'Close'}},
                escape:true
            })
            drawer.show()
        })
        buttons.appendChild(preview)

        // Download
        const download = document.createElement('button')
        download.innerHTML = `${ARTE.Icons.download} Download`
        download.addEventListener('click', ()=>editor.download())
        buttons.appendChild(download)

        // Upload
        const upload = document.createElement('button')
        upload.innerHTML = `${ARTE.Icons.fileOpen} Open`
        upload.addEventListener('click', ()=>editor.upload())
        buttons.appendChild(upload)

        // Clear
        const clear = document.createElement('button')
        clear.innerHTML = `${ARTE.Icons.clear} Clear`
        clear.addEventListener('click', ()=>editor.editorNode.innerHTML = '' )
        buttons.appendChild(clear)
    </script>
```