Machine: Apple M1 Max, 64GB LPDDR5 Hynix RAM, and macOS Sonoma 14.5 (23F79).

```sh
goos: darwin
goarch: arm64
pkg: github.com/ssut/imres
BenchmarkCustomImageDimensions/1200x1800_portrait.jpg-10         	 3738754	       306.9 ns/op	     624 B/op	      15 allocs/op
BenchmarkCustomImageDimensions/1204x800_10bpc_yuv420.avif-10     	  521455	      2229 ns/op	     104 B/op	       4 allocs/op
BenchmarkCustomImageDimensions/128x72_shapes_lzw_planar_10bps.tif-10         	10101445	       116.2 ns/op	     128 B/op	       6 allocs/op
BenchmarkCustomImageDimensions/128x72_shapes_uncompressed.tif-10             	10111957	       117.7 ns/op	     128 B/op	       6 allocs/op
BenchmarkCustomImageDimensions/16383x16383_vp8_white_rgba.webp-10            	26915810	        44.38 ns/op	      80 B/op	       2 allocs/op
BenchmarkCustomImageDimensions/1800x1200_landscape.jpg-10                    	 3816831	       309.0 ns/op	     624 B/op	      15 allocs/op
BenchmarkCustomImageDimensions/320x240.gif-10                                	28413322	        41.47 ns/op	      80 B/op	       2 allocs/op
BenchmarkCustomImageDimensions/386x395_vp8l_loseless.webp-10                 	26107080	        44.52 ns/op	      80 B/op	       2 allocs/op
BenchmarkCustomImageDimensions/386x395_vp8x_lossy_alpha.webp-10              	26041242	        45.66 ns/op	      80 B/op	       2 allocs/op
BenchmarkCustomImageDimensions/400x400_vp8x_animated_webp_rgba.webp-10       	25926769	        45.46 ns/op	      80 B/op	       2 allocs/op
BenchmarkCustomImageDimensions/504x378.tif-10                                	10352632	       116.1 ns/op	     128 B/op	       6 allocs/op
BenchmarkCustomImageDimensions/550x368.jpg-10                                	 5985123	       200.2 ns/op	     400 B/op	      10 allocs/op
BenchmarkCustomImageDimensions/550x368_rgb.png-10                            	27625766	        41.17 ns/op	      80 B/op	       2 allocs/op
BenchmarkCustomImageDimensions/700x476_rgba_srgb.heic-10                     	   38859	     30891 ns/op	     112 B/op	       5 allocs/op
BenchmarkCustomImageDimensions/990x1050_vp8x_animated_webp_rgba.webp-10      	25732344	        45.84 ns/op	      80 B/op	       2 allocs/op
BenchmarkStandardImageDimensions/1200x1800_portrait.jpg-10                   	  776023	      1546 ns/op	   17808 B/op	       4 allocs/op
--- FAIL: BenchmarkStandardImageDimensions/1204x800_10bpc_yuv420.avif
    benchmark_test.go:71: failed to decode config for file 1204x800_10bpc_yuv420.avif: image: unknown format
--- FAIL: BenchmarkStandardImageDimensions/128x72_shapes_lzw_planar_10bps.tif
    benchmark_test.go:71: failed to decode config for file 128x72_shapes_lzw_planar_10bps.tif: image: unknown format
--- FAIL: BenchmarkStandardImageDimensions/128x72_shapes_uncompressed.tif
    benchmark_test.go:71: failed to decode config for file 128x72_shapes_uncompressed.tif: image: unknown format
BenchmarkStandardImageDimensions/16383x16383_vp8_white_rgba.webp-10          	 1288072	       911.9 ns/op	    7792 B/op	       8 allocs/op
BenchmarkStandardImageDimensions/1800x1200_landscape.jpg-10                  	  767598	      1568 ns/op	   17808 B/op	       4 allocs/op
BenchmarkStandardImageDimensions/320x240.gif-10                              	 1292162	       905.2 ns/op	    5872 B/op	      23 allocs/op
BenchmarkStandardImageDimensions/386x395_vp8l_loseless.webp-10               	 1000000	      1095 ns/op	    8552 B/op	      10 allocs/op
BenchmarkStandardImageDimensions/386x395_vp8x_lossy_alpha.webp-10            	 1876236	       637.4 ns/op	    4336 B/op	       7 allocs/op
BenchmarkStandardImageDimensions/400x400_vp8x_animated_webp_rgba.webp-10     	 1837201	       603.2 ns/op	    4336 B/op	       7 allocs/op
--- FAIL: BenchmarkStandardImageDimensions/504x378.tif
    benchmark_test.go:71: failed to decode config for file 504x378.tif: image: unknown format
BenchmarkStandardImageDimensions/550x368.jpg-10                              	  805911	      1534 ns/op	   17808 B/op	       4 allocs/op
BenchmarkStandardImageDimensions/550x368_rgb.png-10                          	 1651404	       790.7 ns/op	    5280 B/op	       5 allocs/op
--- FAIL: BenchmarkStandardImageDimensions/700x476_rgba_srgb.heic
    benchmark_test.go:71: failed to decode config for file 700x476_rgba_srgb.heic: image: unknown format
BenchmarkStandardImageDimensions/990x1050_vp8x_animated_webp_rgba.webp-10    	 1990990	       606.6 ns/op	    4336 B/op	       7 allocs/op
--- FAIL: BenchmarkStandardImageDimensions
FAIL
exit status 1
FAIL	github.com/ssut/imres	38.207s
```