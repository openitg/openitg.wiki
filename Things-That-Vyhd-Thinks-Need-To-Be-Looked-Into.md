warning, incoming dumpstream

* Brittle implementations
    * M-mods
        * Define behavior for tweening in PlayerOptions
    * Extra.ini handling
        * Remove AllowExtraPlayerOptions, unless we have a reason to allow disabling it
        * Centralize speed mod validation (currently duped in OptionRowHandler.cpp and Profile.cpp)
        * Define separate functions for loading from Editable.ini and Extra.ini
    * Custom song handling
        * ITG2 AC's implementation can load songs from the machine profile, should we?
        * Move custom song validation out of Song (into ScreenSelectMusic?)
            * Remove prefs from PrefsManager; register them statically instead
        * SongManager: Keep m_pSongs separate from m_pCustomSongs
        * SongManager: use LoadFromSongDir with a flag for custom songs?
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
* General improvements
    * crypto++
        * get rid
    * LightsMapper
        * Allow per-game default mappings
    * ScreenEdit
        * Add auto-save capabilities to a temporary file
    * Steps
        * Remove hash-based Edit authentication; causes blank Edits on hash failure