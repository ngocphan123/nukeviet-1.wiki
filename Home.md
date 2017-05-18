Welcome to the nukeviet-1 wiki!
### Các công việc dự định làm:
*sửa reload kết quả của thăm dò ý kiến

`INSERT INTO `nv4_users_field` (`fid`, `field`, `weight`, `field_type`, `field_choices`, `sql_choices`, `match_type`, `match_regex`, `func_callback`, `min_length`, `max_length`, `required`, `show_register`, `user_editable`, `show_profile`, `class`, `language`, `default_value`, `system`) VALUES`
`(5, 'answer', 4, 'textbox', '', '', 'none', '', '', 0, 255, 1, 1, 1, 1, 'input', 'a:1:{s:2:"vi";a:2:{i:0;s:11:"Trả lời";i:1;s:0:"";}}', '', 1),`
`(4, 'question', 3, 'textbox', '', '', 'none', '', '', 0, 255, 1, 1, 1, 1, 'input', 'a:1:{s:2:"vi";a:2:{i:0;s:22:"Câu hỏi bảo mật";i:1;s:0:"";}}', '', 1),`
`(3, 'first_name', 2, 'textbox', '', '', 'none', '', '', 0, 255, 0, 1, 1, 1, 'input', 'a:1:{s:2:"vi";a:2:{i:0;s:4:"Tên";i:1;s:0:"";}}', '', 1),`
`(6, 'last_name', 5, 'textbox', '', '', 'none', '', '', 0, 255, 0, 1, 1, 1, 'input', 'a:1:{s:2:"vi";a:2:{i:0;s:20:"Họ và tên đệm";i:1;s:0:"";}}', '', 1),`
`(7, 'gender', 6, 'radio', 'a:2:{i:1;s:3:"Nam";i:2;s:4:"Nữ";}', '', 'none', '', '', 0, 255, 1, 1, 1, 1, 'input', 'a:1:{s:2:"vi";a:2:{i:0;s:12:"Giới tính";i:1;s:0:"";}}', '1', 1),`
`(8, 'birthday', 7, 'date', 'a:1:{s:12:"current_date";i:0;}', '', 'none', '', '', 0, 0, 1, 1, 1, 1, 'input', 'a:1:{s:2:"vi";a:2:{i:0;s:10:"Ngày sinh";i:1;s:0:"";}}', '0', 0);`
