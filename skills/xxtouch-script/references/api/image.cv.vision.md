# OpenCV groups and video files in image.cv 1.5.0

**The grouped calls and handle methods on this page require XXTouch versions after 20261128 (image.cv 1.5.0).**

Load `local cv = require("image.cv")`. Use `cv._VERSION` for the Lua binding version and `cv.version()` for the OpenCV version. When a script must run on 1.4.3 as well, test for the specific group or function before calling it. These names follow the XXTouch Lua bridge.

- [Core and image processing](#core-and-image-processing)
- [Features and registration](#features-and-registration)
- [Segmentation, corners and hashing](#segmentation-corners-and-hashing)
- [QR, ArUco, cascades and HOG](#qr-aruco-cascades-and-hog)
- [Motion and background models](#motion-and-background-models)
- [Image codecs and video files](#image-codecs-and-video-files)

In the tables, `?` marks an optional argument or a result that may be nil. Image coordinates start at zero. A point has `x, y` and a rectangle has `x, y, width, height`, all in pixels. Lua arrays of points, keypoints and matches start at index 1.

`feature`, `capture` and `writer` are examples of handles returned by constructors. Call their methods with a colon. Handles support explicit release. Mat uses Lua garbage collection. For model inference use [ONNX Runtime](onnxruntime.module.md).

## Core and image processing

Use group functions when writing a pipeline of OpenCV operations. The [matrix guide](cv.mat.md) and [top-level function reference](image.cv.functions.md) give positional arguments for the corresponding operators. For high-level screenshot search with percentage confidence, use the published `cv.find_image` or `ImageObject:cv_find_image` interface.

| Task | Grouped calls |
| --- | --- |
| Channels and assembly | `cv.core.split`, `cv.core.merge`, `cv.core.hconcat`, `cv.core.vconcat`, `cv.core.extract_channel`, `cv.core.insert_channel` |
| Layout and coordinates | `cv.core.rotate`, `cv.core.flip`, `cv.core.transpose`, `cv.core["repeat"]`, `cv.core.copy_make_border`, `cv.core.transform`, `cv.core.perspective_transform` |
| Arithmetic | `cv.core.absdiff`, `cv.core.add`, `cv.core.subtract`, `cv.core.multiply`, `cv.core.divide`, `cv.core.add_weighted`, `cv.core.convert_scale_abs` |
| Masking and comparison | `cv.core.compare`, `cv.core.in_range`, `cv.core.copy_to`, `cv.core.set_to`, `cv.core.bitwise_and`, `cv.core.bitwise_or`, `cv.core.bitwise_xor`, `cv.core.bitwise_not` |
| Statistics | `cv.core.sum`, `cv.core.norm`, `cv.core.reduce`, `cv.core.normalize`, `cv.core.mean`, `cv.core.mean_std_dev`, `cv.core.count_non_zero`, `cv.core.find_non_zero`, `cv.core.min_max_loc` |
| Vector components | `cv.core.magnitude`, `cv.core.phase`, `cv.core.cart_to_polar`, `cv.core.polar_to_cart` |

| Task | Grouped calls |
| --- | --- |
| Color, scale and geometry | `cv.imgproc.cvt_color`, `cv.imgproc.resize`, `cv.imgproc.pyr_down`, `cv.imgproc.pyr_up`, `cv.imgproc.get_rect_sub_pix`, `cv.imgproc.get_perspective_transform`, `cv.imgproc.warp_perspective`, `cv.imgproc.get_affine_transform`, `cv.imgproc.warp_affine`, `cv.imgproc.get_rotation_matrix_2d`, `cv.imgproc.remap` |
| Thresholds and smoothing | `cv.imgproc.threshold`, `cv.imgproc.adaptive_threshold`, `cv.imgproc.blur`, `cv.imgproc.gaussian_blur`, `cv.imgproc.median_blur`, `cv.imgproc.bilateral_filter`, `cv.imgproc.equalize_hist`, `cv.imgproc.clahe` |
| Derivatives and morphology | `cv.imgproc.canny`, `cv.imgproc.sobel`, `cv.imgproc.scharr`, `cv.imgproc.laplacian`, `cv.imgproc.erode`, `cv.imgproc.dilate`, `cv.imgproc.morphology_ex`, `cv.imgproc.get_structuring_element` |
| Segmentation and contours | `cv.imgproc.flood_fill`, `cv.imgproc.find_contours`, `cv.imgproc.connected_components_with_stats`, `cv.imgproc.bounding_rect`, `cv.imgproc.contour_area`, `cv.imgproc.arc_length`, `cv.imgproc.approx_poly_dp`, `cv.imgproc.convex_hull`, `cv.imgproc.point_polygon_test` |
| Shape measurements | `cv.imgproc.match_shapes`, `cv.imgproc.fit_ellipse`, `cv.imgproc.fit_ellipse_ams`, `cv.imgproc.fit_ellipse_direct`, `cv.imgproc.rotated_rectangle_intersection`, `cv.imgproc.fit_line`, `cv.imgproc.min_area_rect`, `cv.imgproc.min_enclosing_circle`, `cv.imgproc.min_enclosing_triangle`, `cv.imgproc.intersect_convex_convex`, `cv.imgproc.box_points`, `cv.imgproc.moments`, `cv.imgproc.hu_moments` |
| Matching and measurements | `cv.imgproc.phase_correlate`, `cv.imgproc.create_hanning_window`, `cv.imgproc.calc_hist`, `cv.imgproc.compare_hist`, `cv.imgproc.hough_lines_p`, `cv.imgproc.hough_circles`, `cv.imgproc.distance_transform`, `cv.imgproc.good_features_to_track`, `cv.imgproc.match_template` |
| Drawing | `cv.imgproc.rectangle`, `cv.imgproc.circle`, `cv.imgproc.line`, `cv.imgproc.polylines`, `cv.imgproc.fill_poly`, `cv.imgproc.draw_contours`, `cv.imgproc.get_text_size`, `cv.imgproc.put_text` |

**Choosing the entry point.** `cv.resize(img, w, h)` changes the ImageObject. `cv.imgproc.resize(img, w, h)` returns a new Mat. In grouped calls, explicit `nil` placeholders can precede a final options table. For example, `cv.imgproc.warp_affine(m, transform, w, h, nil, nil, nil, {return_image=true})` returns an ImageObject. The same call to `cv.warp_affine` follows 1.4.3 option placement and returns a Mat. In a grouped warp or border call, a color table followed by a separate options table supplies the border color. An empty color table means black with alpha 255 on four-channel output.

**Depth and masks.** Grouped `add`, `subtract`, `multiply` and `divide` apply a numeric scalar to every channel. Mixed-depth matrix operands require an explicit `dtype`. For example, adding two 8-bit pixels of 200 with `{dtype=5}` returns 400 in float32. The 1.4.3 top-level arithmetic ignored that numeric depth setting. `cv.core.compare` compares mixed Mat values without narrowing them to the left input's depth. Grouped `count_non_zero` and `find_non_zero` inspect single-channel values at their original depth, including negative values and fractions. BGR and BGRA use grayscale conversion. For a flow field, first extract the desired component. Nonzero coordinates are relative to the input Mat or ROI. See [template mask and histogram rules](cv.mat.md#template-matching-and-histograms) for response-map extrema, finite-value checks and bin edges.

**Filters and contours.** Grouped `blur` uses the supplied box size, including even sizes. Grouped `gaussian_blur` accepts a zero kernel dimension with a suitable positive sigma. On a shared ROI, opening and closing can read neighboring parent pixels. Use `border_type="isolated"` for identical ROI boundaries with either setting of `inplace`. Grouped Canny accepts color gradients and ignores BGRA alpha. Grouped derivatives preserve Mat channels and accept an OpenCV depth number or name. Grouped `phase_correlate`, `magnitude`, `phase`, `cart_to_polar` and `polar_to_cart` retain double precision when either input is float64. For signed gradients from an ImageObject, convert to the desired Mat color layout first.

`cv.imgproc.find_contours` accepts a single-channel `int32` label map with `ccomp` or `floodfill`. Its contour list can be passed directly to `draw_contours`, `polylines` or `fill_poly`. Geometric area, arc length and fits accept fractional points. Public ImageObject shape search uses integer vertices. Grouped `good_features_to_track` accepts `uint8` or `float32` and returns points suitable for subpixel refinement.

## Features and registration

| Call | Returns |
| --- | --- |
| `cv.features2d.orb(opts?)` | `feature` |
| `cv.features2d.sift(opts?)` | `feature` |
| `cv.features2d.akaze(opts?)` | `feature` |
| `cv.features2d.brisk(opts?)` | `feature` |
| `cv.features2d.simple_blob_detector(opts?)` | `detector` |
| `cv.features2d.bf_matcher(norm_or_detector?, cross_check?)` | `matcher` |
| `cv.features2d.flann_matcher(index_type?)` | `matcher` |
| `cv.xfeatures2d.surf(opts?)` | `feature` |
| `feature:detect(image, mask?)` | `keypoint[]` |
| `feature:compute(image, keypoints)` | `keypoint[], Mat` |
| `feature:detect_and_compute(image, mask?)` | `keypoint[], Mat` |
| `detector:detect(image, mask?)` | `keypoint[]` |
| `matcher:match(query, train)` | `match[]` |
| `matcher:knn_match(query, train, k)` | `match[][]` |
| `cv.calib3d.find_homography(source, target, opts?)` | `Mat?, Mat?` |
| `cv.calib3d.estimate_affine_2d(source, target, opts?)` | `Mat?, Mat?` |
| `cv.calib3d.estimate_affine_partial_2d(source, target, opts?)` | `Mat?, Mat?` |

Cache the template keypoints and descriptors across frames. A keypoint contains `x, y, size, angle, response, octave, class_id`. A match contains `query_idx, train_idx, img_idx, distance`. The indices address Lua lists directly. A smaller distance is better. A blob detector returns keypoints only. Detector, matcher and feature handles support `detector:release()`, `matcher:release()` and `feature:release()`.

```lua
local cv = require("image.cv")
local feature = cv.features2d.orb({max_features = 800})
local matcher = cv.features2d.bf_matcher(feature)
local template_keys, template_desc = feature:detect_and_compute(template_image)

local function locate(frame)
    local keys, desc = feature:detect_and_compute(frame)
    local source, target = {}, {}
    for _, pair in ipairs(matcher:knn_match(template_desc, desc, 2)) do
        if #pair >= 2 and pair[1].distance < 0.75 * pair[2].distance then
            local best = pair[1]
            source[#source + 1] = template_keys[best.query_idx]
            target[#target + 1] = keys[best.train_idx]
        end
    end
    if #source < 4 then return nil end
    return cv.calib3d.find_homography(source, target, {threshold = 3})
end
```

`bf_matcher(feature)` selects the feature's native distance. Binary ORB, BRISK and default AKAZE descriptors use Hamming. SIFT and SURF use L2. With FLANN, choose `"lsh"` for binary descriptors of at least three bytes per row or `"kdtree"` for floating-point descriptors. Use the default `cross_check=false` for the two-neighbor ratio test. AKAZE also accepts `uint16` and `float32` images. A sparse image may produce empty keypoint and match lists.

Use ORB options `max_features`, `levels`, `scale_factor` and `fast_threshold` to control how many keypoints are detected.

Registration returns a transform and an inlier mask in input order, or `nil, nil` for an unsolved model. RANSAC uses the final model's pixel reprojection error and `threshold`. Geometry options include `method`, `threshold`, `confidence` and `max_iters`. Affine estimators also accept `refine_iters`. The minimum inlier counts are four for a homography, three for an affine transform and two for a partial affine transform. Warp an image with the resulting matrix or project points through it.

## Segmentation, corners and hashing

| Call | Returns |
| --- | --- |
| `cv.imgproc.filter_2d(image, kernel, opts?)` | `Mat` |
| `cv.imgproc.sep_filter_2d(image, kernel_x, kernel_y, opts?)` | `Mat` |
| `cv.imgproc.calc_back_project(image, hist, channels, ranges, scale?)` | `Mat` |
| `cv.imgproc.watershed(image, markers)` | `Mat` |
| `cv.imgproc.grab_cut(image, rect_or_mask, iterations_or_opts?)` | `Mat, Mat, Mat` |
| `cv.imgproc.hough_lines(image, rho, theta, threshold)` | `polar_line[]` |
| `cv.imgproc.line_segment_detector(image, opts?)` | `segment[]` |
| `cv.imgproc.corner_sub_pix(image, corners, opts?)` | `point[]` |
| `cv.img_hash.average_hash(image)` | `Mat` |
| `cv.img_hash.p_hash(image)` | `Mat` |
| `cv.img_hash.block_mean_hash(image, mode?)` | `Mat` |
| `cv.img_hash.compare(first, second)` | `number` |

Convolution accepts `ddepth, delta, border_type, anchor_x, anchor_y`. Use `ddepth="float32"` to preserve negative responses. Back projection takes a single-channel float32 histogram with uniform bins, zero-based channel numbers and one low/high range per dimension. Watershed takes `int32` markers and returns a new label Mat. Hough lines use radians and contain `rho, theta`. Line segments contain `x1, y1, x2, y2`. Compare hashes made by the same algorithm to obtain a Hamming distance.

GrabCut returns three new matrices in order: labels, background model and foreground model. The labels are `uint8` with codes 0 (background), 1 (foreground), 2 (probable background) and 3 (probable foreground). A rectangle starts initialization. To continue, edit the labels and pass both prior models together.

```lua
local segment = cv.imgproc.grab_cut
local labels, bg, fg = segment(frame, {x=12, y=10, width=60, height=80}, 3)
labels:set(32, 25, 1)
labels, bg, fg = segment(frame, labels, {
    background_model = bg, foreground_model = fg, iterations = 2,
})
```

## QR, ArUco, cascades and HOG

| Call | Returns |
| --- | --- |
| `cv.objdetect.qr_code_detector()` | `qr` |
| `cv.objdetect.cascade_classifier(path)` | `cascade?, string?` |
| `cv.objdetect.hog_descriptor(detector_path?)` | `hog?, string?` |
| `qr:detect(image)` | `point[]` |
| `qr:decode(image, corners)` | `string?, Mat?` |
| `qr:detect_and_decode(image)` | `string?, point[], Mat?` |
| `cv.aruco.detect_markers(image, dictionary?)` | `marker[], point[][]` |
| `cascade:detect_multi_scale(image, opts?)` | `rect[]` |
| `hog:detect_multi_scale(image, opts?)` | `rect[], number[]` |
| `hog:compute(image)` | `Mat` |

QR detection returns an empty corner list when there is no detection. A decode failure returns nil for both text and the rectified image. Each ArUco marker contains `id` and four `corners`. The second return value contains rejected quadrilaterals. The default dictionary is `"4x4_50"`. Cascade and HOG constructors report file-load errors as `nil, error`. HOG without a path loads the built-in pedestrian detector. Its window strides must be positive multiples of the corresponding block stride. Use `qr:release()`, `cascade:release()` and `hog:release()` when finished.

## Motion and background models

| Call | Returns |
| --- | --- |
| `cv.video.find_transform_ecc(template_image, image, opts?)` | `number, Mat` |
| `cv.video.calc_optical_flow_pyr_lk(previous, current, points, opts?)` | `point[], boolean[], number[]` |
| `cv.video.calc_optical_flow_farneback(previous, current, opts?)` | `Mat` |
| `cv.video.background_subtractor_mog2(opts?)` | `background` |
| `cv.video.background_subtractor_knn(opts?)` | `background` |
| `background:apply(image, learning_rate?)` | `Mat` |
| `background:get_background_image()` | `Mat?` |

Lucas–Kanade tracks points between same-sized, same-channel `uint8` frames. Pair each returned point with its boolean status before using its displacement or error. Options include `window`, `max_level`, `max_iters`, `epsilon` and `min_eigen_threshold`. Farnebäck returns a `float32C2` field with horizontal and vertical displacement. ECC takes two `uint8` or two `float32` frames and returns a correlation score followed by the warp Mat. Choose `motion="translation"`, `"euclidean"`, `"affine"` or `"homography"` for ECC. Use `pcall` if the scene can be textureless or the frames may have no overlap.

Keep a background handle across frames. `get_background_image()` may return nil before the first successful update. KNN accepts `uint8`; MOG2 also accepts `float32` intensities in the 0–255 range. Use `background:release()` when finished.

## Image codecs and video files

| Call | Returns |
| --- | --- |
| `cv.imgcodecs.imread(path, mode?)` | `Mat?, string?` |
| `cv.imgcodecs.imwrite(path, image, params?)` | `boolean, string?` |
| `cv.imgcodecs.imdecode(bytes, mode?)` | `Mat?, string?` |
| `cv.imgcodecs.imencode(extension, image, params?)` | `string?, string?` |
| `cv.videoio.open_file(path)` | `capture?, string?` |
| `cv.videoio.open_writer(path, fourcc, fps, width, height, color?, opts?)` | `writer?, string?` |
| `capture:read()` | `Mat?` |
| `capture:get(property)` | `number` |
| `capture:set(property, value)` | `boolean` |
| `writer:write(frame)` | `boolean, string?` |
| `writer:release()` | no values on success, `false, error` on failure |

Use `"color"`, `"gray"` or `"unchanged"` when decoding. For lossless handling of hidden RGB in a transparent PNG, keep the decoded Mat and encode it directly. `imwrite` reports file errors as `false, error` and replaces the destination on success. Encoding parameters are integer key/value pairs.

```lua
local cv = require("image.cv")
local capture = assert(cv.videoio.open_file(input_path))
local ok = capture:set("pos_msec", 450)
if ok then
    local index = capture:get("pos_frames")
    local frame = capture:read()
    if frame then print(index, frame:size()) end
end
capture:release()
```

A capture exposes `width`, `height`, `fps`, `frame_count`, `pos_frames`, `pos_msec`, `fourcc` and `codec_fourcc`. A successful seek sets the zero-based index of the next frame to read. Read the reported index before consuming the frame. Millisecond seeks use display timestamps, including on variable-frame-rate input. A failed seek preserves the pending frame and position. A read at end of file returns nil. Query `codec_fourcc` for the file's codec and `fourcc` for the decoder's pixel format.

For MJPEG AVI use `"MJPG"`. MP4 and MOV can use `"avc1"` or `"H264"` subject to device support. Fractional frame rates such as 29.97 are supported. Pass an options table directly after the dimensions or after the positional color boolean. The positional boolean takes precedence. Existing paths are protected by default. Set `overwrite=true` to allow replacement on successful finalization.

```lua
-- frames contains Mats of the same size and color layout.
local width, height = frames[1]:size()
local writer = assert(cv.videoio.open_writer(output_path, "MJPG", 29.97,
    width, height, {color = true, overwrite = true}))
for _, frame in ipairs(frames) do
    local written, err = writer:write(frame)
    if not written then error(err) end
end
local closed, err = writer:release()
if closed == false then error(err) end
```

`write` returns true on acceptance and `false, error` on rejection. Only accepted frames advance the timestamp. Frame shape and type errors may raise a Lua error. Successful `release` returns no values. Failure returns `false, error`. Explicitly finalize after at least one accepted frame. An abandoned writer discards its temporary output and preserves the previous destination.
