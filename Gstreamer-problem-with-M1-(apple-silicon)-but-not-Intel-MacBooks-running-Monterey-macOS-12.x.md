For the M1 macs The h264parse Gstreamer element is rejecting the PPS/SPS NAL unit of the video stream
X sps NAL X pps NAL X video NAL X video NAL X video NAL.....     where X = 0x00 0x00 0x00 0x01

```
sps size = 21
27 64 00 2a ac 56 50 1e 00 89 f9 66 e0 20 20 c0 da 08 84 65 80 =  (base64)   J2QAKqxWUB4Aiflm4CAgwNoIhGWA
pps size = 4
28 ee 37 27       = (base64)   KO43Jw==
```                
This is h264 Profile@level = High@4.2
The Intel Macs successfully stream AirPlay to GStreamer with h264 High@4.1

The error message from GST_DEBUG=2 is
```
<snip>
0:00:23.297281325 [332m14971[00m 0x55d87b575300 [33;01mWARN   [00m [00m           h264parse
gsth264parse.c:1349:gst_h264_parse_handle_frame:<h264parse0>[00m broken/invalid nal Type: 1 Slice, Size: 2310 will be dropped
0:00:23.314271488 [332m14971[00m 0x55d87b575300 [33;01mWARN   [00m [00m           h264parse gsth264parse.c:1349:gst_h264_parse_handle_frame:<h264parse0>[00m broken/invalid nal Type: 1 Slice, Size: 976 will be dropped
0:00:23.381896351 [332m14971[00m 0x55d87b575300 [33;01mWARN   [00m [00m           h264parse gsth264parse.c:1349:gst_h264_parse_handle_frame:<h264parse0>[00m broken/invalid nal Type: 1 Slice, Size: 530 will be dropped
0:00:23.408719253 [332m14971[00m 0x55d87b575300 [33;01mWARN   [00m [00m           h264parse gsth264parse.c:1349:gst_h264_parse_handle_frame:<h264parse0>[00m broken/invalid nal Type: 1 Slice, Size: 361 will be dropped
<snip>
```
The Intel macs which have no problem have
Sequence Parameter Set:
```
SPS
27 64 00 29 ac 13 16 50 1b 00 89 f9 70 06 a0 20 20 34 98 18 00 2e e0 00 0b b8 2f 7b e0 a0 
PPS
28 ee 1f 2c 
```
The analysis given by h264_analyze from h264bitstream package, commened to show the differences is

From the new M1 Macbook client ( broken GStreamer)
```
!! Found NAL at offset 4 (0x0004), size 21 (0x0015) 
0.8: forbidden_zero_bit: 0 
0.7: nal->nal_ref_idc: 1 
0.5: nal->nal_unit_type: 7 
1.8: sps->profile_idc: 100          <-----------------profile = High (same as  Intel mac)
2.8: sps->constraint_set0_flag: 0 
2.7: sps->constraint_set1_flag: 0 
2.6: sps->constraint_set2_flag: 0 
2.5: sps->constraint_set3_flag: 0 
2.4: sps->constraint_set4_flag: 0 
2.3: sps->constraint_set5_flag: 0 
2.2: reserved_zero_2bits: 0 
3.8: sps->level_idc: 42              <------------level = 4.2  (Intel mac was 4.1)
4.8: sps->seq_parameter_set_id: 0 
4.7: sps->chroma_format_idc: 1 
4.4: sps->bit_depth_luma_minus8: 0 
4.3: sps->bit_depth_chroma_minus8: 0 
4.2: sps->qpprime_y_zero_transform_bypass_flag: 0 
4.1: sps->seq_scaling_matrix_present_flag: 0 
5.8: sps->log2_max_frame_num_minus4: 1    <---------- Intel mac was 8
5.5: sps->pic_order_cnt_type: 0 
5.4: sps->log2_max_pic_order_cnt_lsb_minus4: 2      <---------Intel mac was 10
5.1: sps->num_ref_frames: 4 
6.4: sps->gaps_in_frame_num_value_allowed_flag: 0 
6.3: sps->pic_width_in_mbs_minus1: 119            <--------------Intel mac was  was  107
8.6: sps->pic_height_in_map_units_minus1: 67  
9.1: sps->frame_mbs_only_flag: 1 
10.8: sps->direct_8x8_inference_flag: 1 
10.7: sps->frame_cropping_flag: 1                    
10.6: sps->frame_crop_left_offset: 0                  
10.5: sps->frame_crop_right_offset: 0               
10.4: sps->frame_crop_top_offset: 0                  
10.3: sps->frame_crop_bottom_offset: 4             
11.6: sps->vui_parameters_present_flag: 1 
11.5: sps->vui.aspect_ratio_info_present_flag: 0    <--- Intel Mac was 1, with additional aspect_ratio_info.
11.4: sps->vui.overscan_info_present_flag: 0 
11.3: sps->vui.video_signal_type_present_flag: 1 
11.2: sps->vui.video_format: 5 
12.7: sps->vui.video_full_range_flag: 1 
12.6: sps->vui.colour_description_present_flag: 1 
12.5: sps->vui.colour_primaries: 1 
13.5: sps->vui.transfer_characteristics: 1 
14.5: sps->vui.matrix_coefficients: 6 
15.5: sps->vui.chroma_loc_info_present_flag: 0   <------Intel mac was 1, with chroma_loc_info
15.4: sps->vui.timing_info_present_flag: 0 
15.3: sps->vui.nal_hrd_parameters_present_flag: 0    <----- Intel mac was 1, with nal_hrd_parameters given
15.2: sps->vui.vcl_hrd_parameters_present_flag: 0 
15.1: sps->vui.pic_struct_present_flag: 0            <----------Intel mac was 1
16.8: sps->vui.bitstream_restriction_flag: 1     <-------Intel mac was 0
16.7: sps->vui.motion_vectors_over_pic_boundaries_flag: 1    <------absent in Intel mac 
16.6: sps->vui.max_bytes_per_pic_denom: 2            <------absent in Intel mac                
16.3: sps->vui.max_bits_per_mb_denom: 1                <------absent in Intel mac                
17.8: sps->vui.log2_max_mv_length_horizontal: 16     <------absent in Intel mac                
18.7: sps->vui.log2_max_mv_length_vertical: 16         <------absent in Intel mac                
19.6: sps->vui.num_reorder_frames: 0                       <------absent in Intel mac              
19.5: sps->vui.max_dec_frame_buffering: 4                <------absent in Intel mac                 
20.8: rbsp_stop_one_bit: 1 
20.7: rbsp_alignment_zero_bit: 0 
20.6: rbsp_alignment_zero_bit: 0 
20.5: rbsp_alignment_zero_bit: 0 
20.4: rbsp_alignment_zero_bit: 0 
20.3: rbsp_alignment_zero_bit: 0 
20.2: rbsp_alignment_zero_bit: 0 
20.1: rbsp_alignment_zero_bit: 0 

!! Found NAL at offset 4 (0x0004), size 4 (0x0004) 
0.8: forbidden_zero_bit: 0 
0.7: nal->nal_ref_idc: 1 
0.5: nal->nal_unit_type: 8 
1.8: pps->pic_parameter_set_id: 0 
1.7: pps->seq_parameter_set_id: 0 
1.6: pps->entropy_coding_mode_flag: 1 
1.5: pps->pic_order_present_flag: 0 
1.4: pps->num_slice_groups_minus1: 0 
1.3: pps->num_ref_idx_l0_active_minus1: 0 
1.2: pps->num_ref_idx_l1_active_minus1: 0 
1.1: pps->weighted_pred_flag: 0 
2.8: pps->weighted_bipred_idc: 0 
2.6: pps->pic_init_qp_minus26: 0                <-----------------Intel mac was -1
2.5: pps->pic_init_qs_minus26: 0 
2.4: pps->chroma_qp_index_offset: -1             <-------------Intel mac was 0
2.1: pps->deblocking_filter_control_present_flag: 1 
3.8: pps->constrained_intra_pred_flag: 0 
3.7: pps->redundant_pic_cnt_present_flag: 0 
3.6: pps->transform_8x8_mode_flag: 1 
3.5: pps->pic_scaling_matrix_present_flag: 0 
3.4: pps->second_chroma_qp_index_offset: -1     <--------Intel mac  was 0
3.1: rbsp_stop_one_bit: 1 
```

From the Intel Macbook client (working  GStreamer) running Monterey .
```
!! Found NAL at offset 4 (0x0004), size 30 (0x001E) 
0.8: forbidden_zero_bit: 0 
0.7: nal->nal_ref_idc: 1 
0.5: nal->nal_unit_type: 7 
1.8: sps->profile_idc: 100 
2.8: sps->constraint_set0_flag: 0 
2.7: sps->constraint_set1_flag: 0 
2.6: sps->constraint_set2_flag: 0 
2.5: sps->constraint_set3_flag: 0 
2.4: sps->constraint_set4_flag: 0 
2.3: sps->constraint_set5_flag: 0 
2.2: reserved_zero_2bits: 0 
3.8: sps->level_idc: 41 <-------- level = 4.1   (M1 mac  was 4.2)
4.8: sps->seq_parameter_set_id: 0 
4.7: sps->chroma_format_idc: 1 
4.4: sps->bit_depth_luma_minus8: 0 
4.3: sps->bit_depth_chroma_minus8: 0 
4.2: sps->qpprime_y_zero_transform_bypass_flag: 0 
4.1: sps->seq_scaling_matrix_present_flag: 0 
5.8: sps->log2_max_frame_num_minus4: 8  <---------------M1 mac was 1
5.1: sps->pic_order_cnt_type: 0 
6.8: sps->log2_max_pic_order_cnt_lsb_minus4: 10 <----------M1 mac was 2
6.1: sps->num_ref_frames: 4 
7.4: sps->gaps_in_frame_num_value_allowed_flag: 0 
7.3: sps->pic_width_in_mbs_minus1: 107 <----M1 mac was 119
9.6: sps->pic_height_in_map_units_minus1: 67 
10.1: sps->frame_mbs_only_flag: 1 
11.8: sps->direct_8x8_inference_flag: 1 
11.7: sps->frame_cropping_flag: 1 
11.6: sps->frame_crop_left_offset: 0 
11.5: sps->frame_crop_right_offset: 0 
11.4: sps->frame_crop_top_offset: 0 
11.3: sps->frame_crop_bottom_offset: 4 
12.6: sps->vui_parameters_present_flag: 1 
12.5: sps->vui.aspect_ratio_info_present_flag: 1  <---M1 mac was 0
12.4: sps->vui.aspect_ratio_idc: 0  <---- absent in M1 mac
13.4: sps->vui.overscan_info_present_flag: 0 
13.3: sps->vui.video_signal_type_present_flag: 1 
13.2: sps->vui.video_format: 5 
14.7: sps->vui.video_full_range_flag: 0 
14.6: sps->vui.colour_description_present_flag: 1 
14.5: sps->vui.colour_primaries: 1 
15.5: sps->vui.transfer_characteristics: 1 
16.5: sps->vui.matrix_coefficients: 1 
17.5: sps->vui.chroma_loc_info_present_flag: 1    <-----M1 mac was 0
17.4: sps->vui.chroma_sample_loc_type_top_field: 1 <----absent in M1 mac
17.1: sps->vui.chroma_sample_loc_type_bottom_field: 1 <---- absent in M1 mac
18.6: sps->vui.timing_info_present_flag: 0 
18.5: sps->vui.nal_hrd_parameters_present_flag: 1  <-- M1 mac was 0
18.4: sps->hrd.cpb_cnt_minus1: 0   <--- absent in M1 mac
18.3: sps->hrd.bit_rate_scale: 0   <----absent in M1 mac
19.7: sps->hrd.cpb_size_scale: 3   <----absent in M1 mac
19.3: sps->hrd.bit_rate_value_minus1[ SchedSelIdx ]: 11999 <---absent in M1 mac
23.8: sps->hrd.cpb_size_value_minus1[ SchedSelIdx ]: 5999 <--- absent in M1 mac
26.7: sps->hrd.cbr_flag[ SchedSelIdx ]: 0  <--- absent in M1 mac
26.6: sps->hrd.initial_cpb_removal_delay_length_minus1: 23  <---absent in M1 mac
26.1: sps->hrd.cpb_removal_delay_length_minus1: 23 <-----absent in M1 mac
27.4: sps->hrd.dpb_output_delay_length_minus1: 23 <---absent in M1 mac
28.7: sps->hrd.time_offset_length: 24 <---absent in M1 mac
28.2: sps->vui.vcl_hrd_parameters_present_flag: 0 
28.1: sps->vui.low_delay_hrd_flag: 0 <---absent in M1 mac
29.8: sps->vui.pic_struct_present_flag: 1 <--- 0 in M1 mac
29.7: sps->vui.bitstream_restriction_flag: 0 
29.6: rbsp_stop_one_bit: 1 
29.5: rbsp_alignment_zero_bit: 0 
29.4: rbsp_alignment_zero_bit: 0 
29.3: rbsp_alignment_zero_bit: 0 
29.2: rbsp_alignment_zero_bit: 0 
29.1: rbsp_alignment_zero_bit: 0 
```