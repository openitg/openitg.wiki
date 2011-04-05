* Brittle implementation
    * Custom song handling
        * ITG2 AC's implementation can load songs from the machine profile, should we?
        * Move custom song validation out of Song (into ScreenSelectMusic?)
        * SongManager: Keep m_pSongs separate from m_pCustomSongs
        * SongManager: use LoadFromSongDir with a flag for custom songs?
* Lua subsystem
    * Adopt SM4/SM5's "LUA_REGISTER_DERIVED_CLASS"
    * Remove Luna declarations from headers (which probably requires the above)
    * Implement support for params in messages
* General improvements
    * crypto++
        * get rid
    * LightsMapper
        * Allow per-game default mappings
    * ScreenEdit
        * Add auto-save capabilities to a temporary file
    * Steps
        * Remove hash-based Edit authentication; causes blank Edits on hash failure