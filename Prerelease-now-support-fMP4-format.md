I've released this pre-release version for supporting fMP4 format.

All you must do is add new directive to nginx rtmp.
For example:

```
application fmp4 {
        live on; #enable live
	fragmented_mp4 on; #enable fMP4 format
	fmp4_path /tmp/fmp4; #path to the data directory
	fmp4_nested on; #Use nested directory to save data
	fmp4_fragment 5; #length of fragment
	fmp4_playlist_length 10m; #length of playlist
}
```

TODO:
* I'll extend more directives for this format, for ex: fmp4_continues,....
* I'll support output DVR to MP4
