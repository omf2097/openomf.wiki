TODO:
* Make all scenes work on the new system.
* sound_translation_table in both scene and object needs to be set.
* engine.c is kinda unnecessary nowadays, since most of the stuff moved elsewhere. We should move stuff from engine.c to main.c.
* game_state should be made global, since there is only ever a single instance of it. That way we could refer to it from scenes or objects more easily.
* After making game_state global, scenes and objects should refer to it directly. References and proxy functions in scene.c/.h and object.c/.h should be removed.
* har.c needs most of its functionality back
* Slide operations are not at the moment working. We should try to use object properties to do it, if possible. If not, then just restore old slide_op.
* Music, audiofile, languagefile etc. loader should be added, and loading should be done via ID, not filename.
* Resources path should be set through settings. This should be simple to add after ids.h/.c does all resource loading.
* audio_state should just be set statically in object. No point in mallocing it.
* string.c and ringbuffer.c need to be tested. Maybe add unittests for all utils ?
* New network play ?
* Get keyboard controls via settings file.