warning, incoming dumpstream

* Brittle implementations
    * USB drivers
        * Move USBDevice into arch/USB/
        * Write a separate USBDriver or USBDriver_Impl for HIDs
    * Patching
        * Remove Linux-specific code for getting mountpoints - use FILEMAN->ResolvePath instead
        * Implement cross-platform patching capabilities (universal patch, arcade patch?)
    * Custom song handling
        * ITG2 AC's implementation can load songs from the machine profile, should we?
        * Move custom song validation out of Song (into ScreenSelectMusic?)
            * Remove prefs from PrefsManager; register them statically instead
        * SongManager: Keep m_pSongs separate from m_pCustomSongs
        * SongManager: use LoadFromSongDir with a flag for custom songs?
    * Extra.ini handling
        * Remove AllowExtraPlayerOptions, unless we have a reason to allow disabling it
        * Centralize speed mod validation (currently duped in OptionRowHandler.cpp and Profile.cpp)
        * Define separate functions for loading from Editable.ini and Extra.ini
    * M-mods
        * Define behavior for tweening in PlayerOptions
        * Handle M-mod scrolling separate from m_fScrollSpeed (so it can be tweened)
* Lua subsystem
    * Adopt SM4/SM5's "LUA_REGISTER_DERIVED_CLASS"
    * Remove Luna declarations from headers (which probably requires the above)
    * Implement support for params in messages
* USB profile integration
    * Add "failed_no_signature" load state to Profile (or equivalent hackery)
        * Load scores, data, and songs, but don't save stats when finished
* ITG2 AC functionality
    * Reproduce ITG2 AC's MachineGuid generation from serial key/dongle
    * Fix inaccurate implementation of DiagnosticsUtil::GetNumMachineScores()
* Theme functionality
    * Fix for widescreen (shared background, songwheel, gameplay)
        * Include right-side border for song wheel? (perhaps only in 'home')
    * Fix theme elements not being able to refer to elements in a parent theme
* General improvements
    * crypto++
        * get rid
    * Cache
        * Save cache data in single file format, gzip on save? (cut down on disk access)
        * Look into ganking SM4's name-based caching (does it have any benefits for us?)
    * LightsMapper
        * Allow per-game default mappings
    * ScreenEdit
        * Add auto-save capabilities to a temporary file
    * Steps
        * Remove hash-based Edit authentication; causes blank Edits on hash failure