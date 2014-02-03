1. Install Ruby 2, x64  
   inside a directory **without** spaces (e.g. not Program Files)

2. Install Ruby DevKit, [instructions here](https://github.com/oneclick/rubyinstaller/wiki/Development-Kit#wiki-installation-instructions)  
   inside a directory **without** spaces (e.g. not Program Files)

3. Install Genghis and extra dependencies:  
   ```sh
   gem install genghis
   gem install windows-pr
   gem install win32-process.
   ```

4. Run Genghis:
   ```
   genghisapp
   ```

5. Open [http://localhost:5678/](http://localhost:5678/) if it's not opened automatically.