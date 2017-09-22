```<?php```
```/**```
 ```* @Project NUKEVIET 4.x```
 ```* @Author VINADES.,JSC (contact@vinades.vn)```
 ```* @Copyright (C) 2014 VINADES.,JSC. All rights reserved```
 ```* @License GNU/GPL version 2 or any later version```
 ```* @Createdate 31/05/2010, 00:36```
 ```*/```

```define( 'NV_SYSTEM', true );```

```// Xac dinh thu muc goc cua site```
```define('NV_ROOTDIR', pathinfo(str_replace(DIRECTORY_SEPARATOR, '/', __file__), PATHINFO_DIRNAME));```
```// Ket noi den mainfile.php nam o thu muc goc.```
```$realpath_mainfile = $set_active_op = '';```

```require NV_ROOTDIR . '/includes/mainfile.php';```

```if ($sys_info['allowed_set_time_limit']) {```
	```set_time_limit(1200);```
```}```
```if( NV_CLIENT_IP != '127.0.0.1' )```
```{```
    ```die( NV_CLIENT_IP );```
```}```

```try```
```{```
	```global $db2;```
	```$db2 = new PDO( "pgsql:dbname=3cms_binhphuoc;host=localhost", 'postgres', 'root');```
	```$db2->setAttribute( PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION );```
    ```$db2->setAttribute( PDO::ATTR_CASE, PDO::CASE_LOWER );```
    ```$db2->setAttribute( PDO::ATTR_DEFAULT_FETCH_MODE, PDO::FETCH_ASSOC );```
    ```$db2->setAttribute( PDO::SQLSRV_ATTR_ENCODING, PDO::SQLSRV_ENCODING_UTF8 );```
    ```//$title = iconv( "UTF-8", "ISO-8859-1", $row['name'] );```
    ```//if( empty( $title ) )```
    ```//{```
    ```//  $title = iconv( "UTF-8", "Windows-1252", $row['name'] );```
    ```////}```
```}```
```catch(Exception $e)```
```{```
    ```trigger_error( 'Sorry! Could not connect to data sql server', 256 );```
```}```
```echo('Kết nối xong CSDL');```
```echo '<br>';```
```try```
```{```
	```global $module_data, $lang_im, $lang_fix;```
	```$module_data = 'news';```
	```$lang_im = 'vi';```
	```$lang_fix = $db_config['prefix'] . '_' . $lang_im;```
	```$viewcat = 'viewcat_page_new';```
	```$weight = 0;```
	```$admin_id = 0;```
	```/*update body```
	```updateBodytext();*/```
	```//update image body```
	```updateImageBody();```

	```/*$_query = $db->query("SELECT `catid` FROM `" . $lang_fix . "_" . $module_data . "_cat` WHERE 1");```
	```while ($row = $_query->fetch()) {```
		```$db->query("DROP TABLE IF EXISTS `" . $lang_fix . "_" . $module_data . "_" . $row['catid'] . "`");```
	```}```
		```$result = $db->query('SHOW TABLE STATUS LIKE ' . $db->quote($lang_fix . '\_' . $module_data . '\_%'));```
	```while ($item = $result->fetch()) {```
		```$db->query('TRUNCATE ' . $item['name']);```
	```}```

	```$_sql = 'SELECT catalogueid, name_vn, parentcatalogueid, imagename,link, organizationid FROM catalogue WHERE organizationid = '.$db2->quote('1025').' AND catalogueid IN (SELECT catalogueid FROM article_catalogue)';```
	```$_query = $db2->query( $_sql);```
	```$i=0;```
	```$arr_title = $arr_organ =  array();```
	```while ($row = $_query->fetch()) {```
		```$row['parentcatalogueid'] = 0;```
		```$row['description'] = $row['catalogueid'];```
		```/*$arr_title = explode('TRIAL-',$row['name_vn']);```
		```if(!empty($arr_title[1])) {```
			```preg_match( '/([0-9]+)/', $arr_title[1], $m );```
			```$arr_title = explode($m[0],$arr_title[1]);```
			```$row['name_vn'] = $arr_title[0];```
		```}```
		```$arr_organ = explode('TRIAL-',$row['organizationid']);```
		```if(!empty($arr_organ[1])) {```
			```$arr_organ = explode(' ',$arr_organ[1]);```
			```$row['organizationid'] = $arr_organ[0];```
		```}```
		```if($row['organizationid'] != 1025) continue;*/```
		```/*++$weight;```
		```nv_create_table_cat($weight, $weight, $viewcat, $module_data, $row['name_vn'], change_alias($row['name_vn']), $admin_id, $row['parentcatalogueid'], $row['description']);```
```}die('ok ok');*/```

		```$arr_catalias = $db->query('SELECT description FROM `nv4_vi_news_cat` ')->fetchAll();```
		```$arr_alias = array();```
		```foreach ($arr_catalias as $key => $value) {```
			```$arr_alias[] = $db->quote($value['description']);```
		```}```
		```$str_alias = implode(',',$arr_alias);```
	```$sql_row = $db2->query('SELECT article.articleid,name_writer,createdatetime,modifieddatetime,title_vn,summarycontent_vn,viewsummary_vn,content_vn,viewcontent_vn,startdatetime,```
```enddatetime,approved,imagedetail,imagename,viewable,othersitename,readerid,templateid,showndate,tag,```
```imagecomment_vn,userid_approve,name_approve, catalogueid, counter```
```FROM article, article_catalogue```
 ```WHERE article.articleid = article_catalogue.articleid AND catalogueid IN ('.$str_alias.')');```
	```$allowed_rating = 1;```
	```$hitstotal = 0;```
	```$hitscm = 0;```
	```$total_rating = 0;```
	```$click_rating = 0;```
	```$allowed_comm = 1;```
	```$aray_table_bodyhtml = array();```
	```$homeimgfile = '';```
	```while ($row_news = $sql_row->fetch()) {```
		```$_array = $db->query('SELECT catid, title FROM nv4_vi_news_cat WHERE description = '.$row_news['catalogueid'])->fetchAll();```

		```$hitstotal = $row_news['counter'];```
		```$homeimgfile = $row_news['imagename'];```
		```$catids = array();```
		```foreach ($_array as $key => $_row_i) {```
			```$catids[] = $_row_i['catid'];```
		```}```
		```$catid = $catids[0];```
		```$bodyhtml = $row_news['content_vn'];```
		```$bodyhtml = nv_nl2br($bodyhtml);```
		```$hometext = $row_news['viewsummary_vn'];```
		```$addtime = intval($row_news['createdatetime'] /1000);```
		```$modifitime = intval($row_news['modifieddatetime'] /1000);```
		```$startdatetime = intval($row_news['startdatetime'] /1000);```
		```$enddatetime = intval($row_news['enddatetime'] /1000);```
		```$modifitime = (empty($modifitime)) ? $addtime : $modifitime;```
		```$sql = 'INSERT INTO ' . $lang_fix . '_' . $module_data . '_rows```
				```(catid, listcatid, topicid, admin_id, author, sourceid, addtime, edittime, status, publtime, exptime, archive, title, alias, hometext, homeimgfile, homeimgalt, homeimgthumb, inhome, allowed_comm, allowed_rating, hitstotal, hitscm, total_rating, click_rating) VALUES```
				 ```(```
				 ```' . intval($catid) . ',```
				 ```:listcatid,```
				 ```0,```
				 ```0,```
				 ```:author,```
				 ```0,```
				 ```' . intval($addtime) . ',```
				 ```' . intval($modifitime) . ',```
				 ```1,```
				 ```' . intval($startdatetime) . ',```
				 ```' . intval($enddatetime) . ',```
				 ```1,```
				 ```:title,```
				 ```:alias,```
				 ```:hometext,```
				 ```:homeimgfile,```
				 ```:homeimgalt,```
				 ```:homeimgthumb,```
				 ```1,```
				 ```' . $allowed_comm . ',```
				 ```' . intval($allowed_rating) . ',```
				 ```' . intval($hitstotal) . ',```
				 ```' . intval($hitscm) . ',```
				 ```' . intval($total_rating) . ',```
				 ```' . intval($click_rating) . ')';```

		```$homeimgalt = '';```
		```$homeimgthumb = 2;```
		```$sourcetext = '';```
		```$hometext = nv_get_plaintext($hometext);```
		```$data_insert = array();```
		```$data_insert['listcatid'] = implode(',', $catids);```
		```$data_insert['author'] = $row_news['articleid'];```
		```$data_insert['title'] = $row_news['title_vn'];```

		```$data_insert['alias'] = change_alias($row_news['title_vn']);```
		```$data_insert['hometext'] = $hometext;```
		```$data_insert['homeimgfile'] = $homeimgfile;```
		```$data_insert['homeimgalt'] = $homeimgalt;```
		```$data_insert['homeimgthumb'] = $homeimgthumb;```
```try {```
	```$id = $db->insert_id($sql, 'id', $data_insert);```
	```if ($id > 0) {```
		```//insert detail```
		```$stmt = $db->prepare('INSERT INTO ' . $lang_fix . '_' . $module_data . '_detail (`id`, `titlesite`, `description`, `bodyhtml`, `sourcetext`, `imgposition`, `copyright`, `allowed_send`, `allowed_print`, `allowed_save`, `gid`) VALUES```
					```(' . $id . ',```
					```' . $db->quote($row_news['title_vn']) . ',```
					 ```' . $db->quote($hometext) . ',```
					 ```' . $db->quote($bodyhtml) . ',```
					 ```' . $db->quote($sourcetext) . ',```
					 ```1,```
					 ```1,```
					 ```1,```
					 ```1,```
					 ```1,```
					 ```0```
					 ```)');```
		```$stmt->execute();```
		```foreach ($catids as $catid) {```
		 ```$ct_query[] = (int) $db->exec('INSERT INTO ' . $lang_fix . '_' . $module_data . '_' . $catid . ' SELECT * FROM ' . $lang_fix . '_' . $module_data . '_rows WHERE id=' . $id );```
		 ```}```


		```if (array_sum($ct_query) != sizeof($ct_query)) {```
			```echo '<b>ERROR: ' . $row_news['title_vn'] . '</b><br>';```
		```} else {```
			```echo $row_news['title_vn'] . '<br>';```
		```}```
		```unset($ct_query);```
	```} else {```
		```echo '<b>ERROR: ' . $row_news['title_vn'] . '</b><br>';```
	```}```
```}```
		```catch( PDOException $e )```
		```{```
			```die( $e->getMessage( ) );```
		```}```
	```}```

```die('ok');```
```}```
```catch( PDOException $e )```
```{```
	```die( $e->getMessage( ) );```
```}```
```die( 'Thuc hien xong' );```
```function nv_create_table_news($lang, $module_data, $newcatid)```
```{```
	```global $db, $lang_fix,$module_data ;```
	```$db->query("CREATE TABLE " . $lang_fix . "_" . $module_data . "_" . $newcatid . "(```
	 ```id int(11) unsigned NOT NULL auto_increment,```
	 ```catid smallint(5) unsigned NOT NULL default '0',```
	 ```listcatid varchar(255) NOT NULL default '',```
	 ```topicid smallint(5) unsigned NOT NULL default '0',```
	 ```admin_id mediumint(8) unsigned NOT NULL default '0',```
	 ```author varchar(250) default '',```
	 ```sourceid mediumint(8) NOT NULL default '0',```
	 ```addtime int(11) unsigned NOT NULL default '0',```
	 ```edittime int(11) unsigned NOT NULL default '0',```
	 ```status tinyint(4) NOT NULL default '1',```
     ```weight int(11) NOT NULL default '0',```
	 ```publtime int(11) unsigned NOT NULL default '0',```
	 ```exptime int(11) unsigned NOT NULL default '0',```
	 ```archive tinyint(1) unsigned NOT NULL default '0',```
	 ```title varchar(250) NOT NULL default '',```
	 ```alias varchar(250) NOT NULL default '',```
	 ```hometext text NOT NULL,```
	 ```homeimgfile varchar(255) default '',```
	 ```homeimgalt varchar(255) default '',```
	 ```homeimgthumb tinyint(4) NOT NULL default '0',```
	 ```inhome tinyint(1) unsigned NOT NULL default '0',```
	 ```allowed_comm varchar(255) default '',```
	 ```allowed_rating tinyint(1) unsigned NOT NULL default '0',```
     ```external_link tinyint(1) unsigned NOT NULL default '0',```
	 ```hitstotal mediumint(8) unsigned NOT NULL default '0',```
	 ```hitscm mediumint(8) unsigned NOT NULL default '0',```
	 ```total_rating int(11) NOT NULL default '0',```
	 ```click_rating int(11) NOT NULL default '0',```
	 ```instant_active tinyint(1) NOT NULL default '0',```
     ```instant_template varchar(100) NOT NULL default '',```
	 ```instant_creatauto tinyint(1) NOT NULL default '0',```
	 ```PRIMARY KEY (id),```
	 ```KEY catid (catid),```
	 ```KEY topicid (topicid),```
	 ```KEY admin_id (admin_id),```
	 ```KEY author (author),```
	 ```KEY title (title),```
	 ```KEY addtime (addtime),```
	 ```KEY edittime (edittime),```
	 ```KEY publtime (publtime),```
	 ```KEY exptime (exptime),```
	 ```KEY status (status),```
	 ```KEY instant_active (instant_active),```
	 ```KEY instant_creatauto (instant_creatauto)```
	```) ENGINE=MyISAM");```

```}```

```function nv_create_table_cat($term_id, $weight, $viewcat, $module_data, $name, $slug, $admin_id, $parent = 0, $description = '')```
```{```
	```global $db, $lang_fix ;```
	```$sql = "INSERT INTO " . $lang_fix . "_" . $module_data . "_cat (catid, parentid, title, titlesite, alias, description, image, viewdescription, weight, sort, lev, viewcat, numsubcat, subcatid, inhome, numlinks, newday, keywords, admins, add_time, edit_time, groups_view) VALUES```
			```(" . $term_id . ", :parentid, :title, :titlesite, :alias, :description, '', '', :weight, '0', '0', :viewcat, '0', :subcatid, '1', '3', '2', :keywords, :admins, " . NV_CURRENTTIME . ", " . NV_CURRENTTIME . ", :groups_view)";```

	```$data_insert = array();```
	```$data_insert['parentid'] = $parent;```
	```$data_insert['title'] = $name;```
	```$data_insert['titlesite'] = $name;```
	```$data_insert['alias'] = $slug.'-'.$term_id;```
	```$data_insert['description'] = $description;```
	```$data_insert['weight'] = $weight;```
	```$data_insert['viewcat'] = $viewcat;```
	```$data_insert['subcatid'] = '';```
	```$data_insert['keywords'] = '';```
	```$data_insert['admins'] = '';```
	```$data_insert['groups_view'] = '6';```
	```$newcatid = 0;```

	```$newcatid = $db->insert_id($sql, 'catid', $data_insert);```

	```if ($newcatid > 0) {```
		```try {```
		```nv_create_table_news(NV_LANG_DATA, $module_data, $newcatid);```
		```}```
		```catch (PDOException $e) {```
			```die($e->getMessage());```
		```}```
		```$test =1;```
		```/*if (!defined('NV_IS_ADMIN_MODULE')) {```
			```$db->query('INSERT INTO ' . $lang_fix . '_' . $module_data . '_admins (userid, catid, admin, add_content, pub_content, edit_content, del_content) VALUES (' . $admin_id . ', ' . $newcatid . ', 1, 1, 1, 1, 1)');```
		```}*/```
	```} else {```
		```$error .= '<br>Error: ' . $data_insert['title'];```
		```print_r($data_insert);```
		```echo '<br/>'.$sql;```
		```die($error);```
	```}```
```}```

```function nv_get_plaintext($string, $keep_image = false, $keep_link = false)```
```{```
	```// Get image tags```
	```if ($keep_image) {```
		```if (preg_match_all("/\<img[^\>]*src=\"([^\"]*)\"[^\>]*\>/is", $string, $match)) {```
			```foreach ($match[0] as $key => $_m) {```
				```$textimg = '';```
				```if (strpos($match[1][$key], 'data:image/png;base64') === false) {```
					```$textimg = " " . $match[1][$key];```
				```}```
				```if (preg_match_all("/\<img[^\>]*alt=\"([^\"]+)\"[^\>]*\>/is", $_m, $m_alt)) {```
					```$textimg .= " " . $m_alt[1][0];```
				```}```
				```$string = str_replace($_m, $textimg, $string);```
			```}```
		```}```
	```}```

	```// Get link tags```
	```if ($keep_link) {```
		```if (preg_match_all("/\<a[^\>]*href=\"([^\"]+)\"[^\>]*\>(.*)\<\/a\>/isU", $string, $match)) {```
			```foreach ($match[0] as $key => $_m) {```
				```$string = str_replace($_m, $match[1][$key] . " " . $match[2][$key], $string);```
			```}```
		```}```
	```}```

	```$string = str_replace(' ', ' ', strip_tags($string));```
	```return preg_replace('/[ ]+/', ' ', $string);```
```}```

```function updateBodytext() {```
	```global $db, $lang_fix, $module_data, $db2, $nv_Request ;```
	```$sql_text = $db->query('SELECT * FROM nv4_vi_news_rows');```

	```while($row_detail = $sql_text->fetch()) {```
	    ```$arr_time = $db2->query('SELECT createdatetime, startdatetime, name_writer FROM article WHERE articleid = '.$row_detail['author'])->fetch();```
	    ```$createdatetime = intval($arr_time['createdatetime'] /1000);```
	    ```$startdatetime = intval($arr_time['startdatetime'] /1000);```
	    ```$startdatetime = (empty($startdatetime)) ? $createdatetime : $startdatetime;```
	    ```$db->query('UPDATE `nv4_vi_news_cat` SET description = "" WHERE catid = '.$row_detail['catid']);```
	    ```$db->query('UPDATE `nv4_vi_news_rows` SET publtime = '.$startdatetime.', author = '.$db->quote($arr_time['name_writer']).' WHERE id = '.$row_detail['id']);```
	    ```$db->query('UPDATE nv4_vi_news_'.$row_detail['catid'].' SET publtime = '.$startdatetime.', author = '.$db->quote($arr_time['name_writer']).' WHERE id = '.$row_detail['id']);```
	    ```/*$bodyhtml = $db2->query('SELECT content_vn FROM article WHERE articleid = '.$row_detail['author'])->fetchColumn();```
		```$db->query('UPDATE `nv4_vi_news_detail` SET bodyhtml = '.$db->quote($bodyhtml).' WHERE id = '.$row_detail['id']);*/```

	```}```
	```die('ok');```
```}```

```function updateImageBody() {```
	```global $db, $lang_fix, $module_data, $db2, $nv_Request ;```
	```$sql_text = $db->query('SELECT * FROM nv4_vi_news_detail');```
	```while($row_detail = $sql_text->fetch()) {```
		```$row_detail ['bodyhtml'] = str_replace ( 'alt=""', '', $row_detail ['bodyhtml'] );```
		```if (preg_match_all ( "/\<img[^\>]*src=\"([^\"]*)\"[^\>]*\>/is", $row_detail ['bodyhtml'], $match )) {```
			```foreach ( $match [0] as $key => $_m ) { print_r($match [1] [$key].'<br/>');print_r($row_detail ['id'].'<br/>');```
				```$str = 'http://baodientu.chinhphu.vn/Uploaded_VGP';```
				```$arr_check = explode ( $str, $match [1] [$key] );```
				```if(sizeof ( $arr_check ) >= 2) {```
					```$image_url = $str . $arr_check[1];```
					```$row_detail ['bodyhtml'] = str_replace ( $match [1] [$key], $image_url, $row_detail ['bodyhtml'] );```
					```$db->query ( 'update ' . NV_PREFIXLANG . '_' . $module_data . '_detail set bodyhtml=' . $db->quote ( $row_detail ['bodyhtml'] ) . ' where id=' . $row_detail ['id'] );```
					```print_r($row_detail ['id'].'<br/>');```
					```continue;```
				```}```
				```/*$arr_check = explode ( $str, $match [1] [$key] );```
				```if (sizeof ( $arr_check ) < 2)```
					```continue;```
					```$image_url = str_replace ( $str, 'chonthanh', $match [1] [$key] );```
					```// tạo cấu trúc thư mục```
				```$currentpath = dirname ( $image_url );```
					```if (file_exists ( NV_ROOTDIR . '/uploads/' . $module_data . '/' . $currentpath )) {```
						```$upload_real_dir_page = NV_ROOTDIR . '/uploads/' . $module_data . '/' . $currentpath;```
					```} else {```
						```$upload_real_dir_page = NV_ROOTDIR . '/uploads/' . $module_data . '/'. $currentpath;```
						```$e = explode ( '/', $currentpath );```
						```if (! empty ( $e )) {```
							```$cp = '';```
							```foreach ( $e as $p ) {```
								```if (! empty ( $p ) and ! is_dir ( NV_UPLOADS_REAL_DIR . '/' . $module_data . $cp . $p )) {```
									```$mk = nv_mkdir ( NV_UPLOADS_REAL_DIR . '/' . $module_data . $cp, $p );```
									```if ($mk [0] > 0) {```
										```$upload_real_dir_page = $mk [2];```
										```try {```
											```$db->query ( "INSERT INTO " . NV_UPLOAD_GLOBALTABLE . "_dir (dirname, time) VALUES ('" . NV_UPLOADS_DIR . "/" . $cp . $p . "', 0)" );```
										```} catch ( PDOException $e ) {```
											```trigger_error ( $e->getMessage () );```
										```}```
									```}```
								```} elseif (! empty ( $p )) {```
									```$upload_real_dir_page = NV_UPLOADS_REAL_DIR . '/' . $module_data . $cp . $p;```
								```}```
								```$cp .= $p . '/';```
							```}```
						```}```
						```$upload_real_dir_page = str_replace ( '\\', '/', $upload_real_dir_page );```
					```}```

					```// copy ảnh sang thư mục uploads của nukeviet```
					```//@nv_copyfile ( NV_ROOTDIR . '/images/' . $image_url, NV_ROOTDIR . '/uploads/' . $module_data . '/'.$image_url );```

					```//download ảnh```
					```$_image = new NukeViet\Files\Image($match [1] [$key], NV_MAX_WIDTH, NV_MAX_HEIGHT);```
					```$_image->save(NV_ROOTDIR . '/uploads/' . $module_data, $image_url );```

					```// thay thế lại đường dẫn ảnh trong nội dung```
					```$row_detail ['bodyhtml'] = str_replace ( $match [1] [$key], '/uploads/' . $module_data . '/'. $image_url, $row_detail ['bodyhtml'] );```
					```$db->query ( 'update ' . NV_PREFIXLANG . '_' . $module_data . '_detail set bodyhtml=' . $db->quote ( $row_detail ['bodyhtml'] ) . ' where id=' . $row_detail ['id'] );```
					```print_r($row_detail ['id'].'<br/>');```
```*/```
			```}```
		```}```
	```}```
	```die('ok');```
```}```