The goals for the project are...

### For version 1.0.0
* Have a wrapper for all (or most) of b3sum's features
  * ~Generate hash for a file~
  * ~Generate hashes for multiple files~
  * Generate hash for a string value
  * Disable Memory mapping option
  * raw output bytes option
  * Key derivation mode?
  * Keyed mode?
* Add some extra functionality that would be useful in scripts
  * Compare two files
  * Compare file hash to a known hash value



### For version 2.0.0
* Incorporate BLAKE3 Rust code as a library that can be packaged with the module
* Re-work b3sum wrappers to keep alongside the incorporated library as a fallback and/or verification measure
* Add more PowerShell-specific functionality (TBD)