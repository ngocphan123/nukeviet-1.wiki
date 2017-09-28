<?php
/**
 * @Project NUKEVIET 4.x
 * @Author VINADES.,JSC (contact@vinades.vn)
 * @Copyright (C) 2014 VINADES.,JSC. All rights reserved
 * @License GNU/GPL version 2 or any later version
 * @Createdate 31/05/2010, 00:36
 */
define ( 'NV_SYSTEM', true );

// Xac dinh thu muc goc cua site
define ( 'NV_ROOTDIR', pathinfo ( str_replace ( DIRECTORY_SEPARATOR, '/', __file__ ), PATHINFO_DIRNAME ) );
// Ket noi den mainfile.php nam o thu muc goc.
$realpath_mainfile = $set_active_op = '';

require NV_ROOTDIR . '/includes/mainfile.php';

if ($sys_info ['allowed_set_time_limit']) {
	set_time_limit ( 1200 );
}
if (NV_CLIENT_IP != '127.0.0.1') {
	die ( NV_CLIENT_IP );
}

try {
	global $db2;
	$db2 = new PDO ( "pgsql:dbname=3cms_binhphuoc;host=localhost", 'postgres', 'root' );
	$db2->setAttribute ( PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION );
	$db2->setAttribute ( PDO::ATTR_CASE, PDO::CASE_LOWER );
	$db2->setAttribute ( PDO::ATTR_DEFAULT_FETCH_MODE, PDO::FETCH_ASSOC );
	$db2->setAttribute ( PDO::SQLSRV_ATTR_ENCODING, PDO::SQLSRV_ENCODING_UTF8 );
	// $title = iconv( "UTF-8", "ISO-8859-1", $row['name'] );
	// if( empty( $title ) )
	// {
	// $title = iconv( "UTF-8", "Windows-1252", $row['name'] );
	// //}
} catch ( Exception $e ) {
	trigger_error ( 'Sorry! Could not connect to data sql server', 256 );
}
echo ('Kết nối xong CSDL');
echo '<br>';
try {
	global $module_data, $lang_im, $lang_fix;
	$module_data = 'news';
	$lang_im = 'vi';
	$lang_fix = $db_config ['prefix'] . '_' . $lang_im;
	$domain_img = 'http://phuoclong.binhphuoc.gov.vn/3cms/upload/phuoclong/';
	$domain = 'http://phuoclong.binhphuoc.gov.vn';
	$id_domain = 1021;

	$idold = $nv_Request->get_string('id', 'get', '0');
	if($idold == '0') {
		$_query = $db->query("SELECT `catid` FROM `" . $lang_fix . "_" . $module_data . "_cat` WHERE 1");
		while ($row = $_query->fetch()) {
			$db->query("DROP TABLE IF EXISTS `" . $lang_fix . "_" . $module_data . "_" . $row['catid'] . "`");
		}
		$result = $db->query('SHOW TABLE STATUS LIKE ' . $db->quote($lang_fix . '\_' . $module_data . '\_%'));
		while ($item = $result->fetch()) {
			$db->query('TRUNCATE ' . $item['name']);
		}
		// Thêm cat
		addCat ($id_domain);
		$arr_catalias = $db->query ( 'SELECT description FROM `nv4_vi_news_cat` ' )->fetchAll ();
		$arr_alias = array ();
		foreach ( $arr_catalias as $key => $value ) {
			$arr_alias [] = $db->quote ( $value ['description'] );
		}
		$str_alias = implode ( ',', $arr_alias );

	}
	elseif($idold == $id_end) {
		updateCatHome();
	}
	else {
		$arr_catalias = $db->query ( 'SELECT description FROM `nv4_vi_news_cat` ' )->fetchAll ();
		$arr_alias = array ();
		foreach ( $arr_catalias as $key => $value ) {
			$arr_alias [] = $db->quote ( $value ['description'] );
		}
		$str_alias = implode ( ',', $arr_alias );
	}
	//Thêm rows
	addRow($domain, $domain_img, $idold, $str_alias);

} catch ( PDOException $e ) {
	die ( $e->getMessage () );
}

//update cat ngoài home
function updateCatHome() {
	global $db, $lang_fix, $module_data;
	$count = $count_sum = 0;
	$_query = $db->query("SELECT `catid` FROM `" . $lang_fix . "_" . $module_data . "_cat` WHERE 1");
	while ($row = $_query->fetch()) {
		$count_sum = $db->query("SELECT COUNT(*) FROM `" . $lang_fix . "_" . $module_data . "_" . $row['catid'] . "`")->fetchcolumn();
		$count = $db->query("SELECT COUNT(*) FROM `" . $lang_fix . "_" . $module_data . "_" . $row['catid'] . "` WHERE exptime != 0 AND exptime < ". NV_CURRENTTIME)->fetchcolumn();
		if($count_sum == $count) {
			$db->query ( 'update ' . NV_PREFIXLANG . '_' . $module_data . '_cat set inhome = 0, description = "" where catid =' . $row['catid'] );
		}
		else {
			$db->query ( 'update ' . NV_PREFIXLANG . '_' . $module_data . '_cat set description = "" where catid=' . $row['catid'] );
		}
	}
	die('----------Lấy dữ liệu thành công--------');
}

/*Lấy bài viết*/
function addRow($domain_site, $domain_img, $idold, $str_alias) {
	global $db, $lang_fix, $module_data, $db2, $nv_Request, $global_config;
	$limit = 100;
	$id_check = 0;
	$sql_row = $db2->query ( 'SELECT article.articleid,name_writer,createdatetime,modifieddatetime,title_vn,summarycontent_vn,viewsummary_vn,content_vn,viewcontent_vn,startdatetime,
enddatetime,approved,imagedetail,imagename,viewable,othersitename,readerid,templateid,showndate,tag,
imagecomment_vn,userid_approve,name_approve, catalogueid, counter
FROM article, article_catalogue
 WHERE article.articleid = article_catalogue.articleid AND catalogueid IN (' . $str_alias . ') AND article.articleid > '.$idold .' LIMIT '.$limit .' OFFSET 0' );
	$allowed_rating = 1;
	$hitstotal = 0;
	$hitscm = 0;
	$total_rating = 0;
	$click_rating = 0;
	$allowed_comm = 1;
	$aray_table_bodyhtml = array ();
	$homeimgfile = '';
	if(!is_dir(NV_UPLOADS_REAL_DIR . '/news/file')){
		$mk_file = nv_mkdir ( NV_UPLOADS_REAL_DIR . '/news', 'file' );
	}

	while ( $row_news = $sql_row->fetch () ) {
		$id = 0;
		$_array = $db->query ( 'SELECT catid, title FROM nv4_vi_news_cat WHERE description = ' . $row_news ['catalogueid'] )->fetchAll ();
		$hitstotal = $row_news ['counter'];

		$catids = array ();
		foreach ( $_array as $key => $_row_i ) {
			$catids [] = $_row_i ['catid'];
		}
		$catid = $catids [0];

		$hometext = $row_news ['viewsummary_vn'];
		$addtime = intval ( $row_news ['createdatetime'] / 1000 );
		$modifitime = intval ( $row_news ['modifieddatetime'] / 1000 );
		$startdatetime = intval ( $row_news ['startdatetime'] / 1000 );
		$enddatetime = intval ( $row_news ['enddatetime'] / 1000 );
		$modifitime = (empty ( $modifitime )) ? $addtime : $modifitime;

		/*xử lý ảnh minh họa*/
		$homeimgthumb = 0;
		$homeimgfile = $row_news ['imagename'];
		if (! empty ( $row_news ['imagename'] )) {
			$dirimg = "";
			$month_upload_dir = nv_mkdir ( NV_UPLOADS_REAL_DIR . '/news', date ( "Y", $addtime ) ); // Thu muc uploads theo thang
			if (! empty ( $month_upload_dir [0] ) and is_writable ( NV_UPLOADS_REAL_DIR . '/news/' . date ( "Y", $addtime ) )) {
				$dirimg = date ( "Y", $addtime ) . "/";
				nv_mkdir ( NV_ROOTDIR . '/assets/news', date ( "Y", $addtime ) ); // Thu muc uploads theo
			}

			$homeimgfile = $dirimg .'/'. $row_news ['imagename'];

			$homeimgfile = NV_UPLOADS_REAL_DIR . "/news/" . $homeimgfile;

			$arr_url = explode ( ' ', $row_news ['imagename'] );
			if(!empty($arr_url[1])) {
				$row_news ['imagename'] = implode("%20",$arr_url);
			}
			$link_copy = $domain_img.'articles/'.$row_news ['imagename'];

			$image = new NukeViet\Files\Image ( $link_copy, NV_MAX_WIDTH, NV_MAX_HEIGHT );
			$image->resizeXY ( $module_config ['news'] ['homewidth'], $module_config ['news'] ['homeheight'] );
			$image->save ( NV_UPLOADS_REAL_DIR . '/news/' . $dirimg, $row_news ['imagename'], 95 );
			$image_info = $image->create_Image_info;
			$kt = 0;
			if(empty($image_info['src'])) {
				$link_copy = $domain_img.'Image/articles/'.$row_news ['imagename'];
				$image = new NukeViet\Files\Image ( $link_copy, NV_MAX_WIDTH, NV_MAX_HEIGHT );
				$image->resizeXY ( $module_config ['news'] ['homewidth'], $module_config ['news'] ['homeheight'] );
				$image->save ( NV_UPLOADS_REAL_DIR . '/news/' . $dirimg, $row_news ['imagename'], 95 );
				$image_info = $image->create_Image_info;
				if(empty($image_info['src'])) {
					$homeimgfile = '';
				}
				else
					$kt = 1;
			}
			else {
				$kt = 1;
			}
			if($kt == 1) {
				$homeimgthumb = 2;
				$newfile = string_to_filename ( basename ( $row_news ['imagename'] ) );
				nv_renamefile ( NV_ROOTDIR . '/uploads/' . $module_data . '/' . $dirimg . '/' . $row_news ['imagename'], NV_ROOTDIR . '/uploads/' . $module_data . '/' . $dirimg . '/' . $newfile );
				$homeimgfile = $dirimg . $newfile;
			}

		}

		/*Xử lý ảnh của body*/
		$row_news ['content_vn'] = str_replace ( 'alt=""', '', $row_news ['content_vn'] );
		if (preg_match_all ( "/\<img[^\>]*src=\"([^\"]*)\"[^\>]*\>/is", $row_news ['content_vn'], $match )) {
			foreach ( $match [0] as $key => $_m ) {
		      if (preg_match_all ( "/^http:\/\/www.binhphuoc.gov.vn\/3cm\/3cms/", $match [1] [$key], $domain )) {
					continue;
				} elseif (preg_match_all ( "/^http:\/\/vnexpress.net\/Files\/Subject/", $match [1] [$key], $domain )) {
					continue;
				} elseif (preg_match_all ( "/^http:\/\/phienbancu.tuoitre.vn/", $match [1] [$key], $domain )) {
					continue;
				} elseif (preg_match_all ( "/^file:\/\//", $match [1] [$key], $domain )) {
					continue;
				} elseif (preg_match_all ( "/^http:\/\/www.thanhnien.com.vn\/Picture20116\/", $match [1] [$key], $domain )) {
					continue;
				} elseif (preg_match_all ( "/^http:\/\/images1.tuoitre.vn\/", $match [1] [$key], $domain )) {
					continue;
				} elseif (preg_match_all ( "/^http:\/\/images.tuoitre.vn/", $match [1] [$key], $domain )) {
					continue;
				} elseif (preg_match_all ( "/^https:\/\/one.chinhphu.vn:7575/", $match [1] [$key], $domain )) {
					continue;
				} elseif (preg_match_all ( "/^http:\/\/vtcdn.com/", $match [1] [$key], $domain )) {
					continue;
				} elseif (preg_match_all ( "/^http:\/\/www.thanhnien.com.vn\/Pictures201406", $match [1] [$key], $domain )) {
					continue;
				} else
					$link_copy_body =  $domain_site.$match [1] [$key];
					$textimg = '';
					if (strpos ( $match [1] [$key], 'data:image/png;base64' ) === false) {
						$textimg = $match [1] [$key];
					}
					if (preg_match_all ( "/\<img[^\>]*alt=\"([^\"]+)\"[^\>]*\>/is", $_m, $m_alt )) {
						$textimg .= $m_alt [1] [0];
					}
					$e = explode ( '/', $textimg );
					$name_img = $e [sizeof ( $e ) - 1];
					$name_img_file = NV_UPLOADS_REAL_DIR . "/news/" . $dirimg . $name_img;
					$link_copy_body = rawurldecode($link_copy_body);
					$_image = new NukeViet\Files\Image ( $link_copy_body, NV_MAX_WIDTH, NV_MAX_HEIGHT );
					$_image->save ( NV_ROOTDIR . '/uploads/' . $module_data . '/' . $dirimg, $name_img );
					$image_info = $image->create_Image_info;
					$kt = 0;
					if(empty($image_info['src'])) {
						print_r('<br/>---------LỖI ẢNH----------:'.$match [1] [$key].'<br/>');
					}
					else {
						$kt = 1;
					}
					if($kt == 1) {
						$newfile = string_to_filename ( basename ( $name_img ) );
						nv_renamefile ( NV_ROOTDIR . '/uploads/' . $module_data . '/' . $dirimg . '/' . $name_img, NV_ROOTDIR . '/uploads/' . $module_data . '/' . $dirimg . '/' . $newfile );
						// thay thế lại đường dẫn ảnh trong nội dung
						$row_news ['content_vn'] = str_replace ( $match [1] [$key], '/uploads/' . $module_data . '/' . $dirimg . $newfile, $row_news ['content_vn'] );
					}
			}
		}

		/*Lấy file document*/
		nv_mkdir (NV_UPLOADS_REAL_DIR . '/news/file', date ( "Y", $addtime ) );
		if (! empty ( $month_upload_dir [0] ) and is_writable ( NV_UPLOADS_REAL_DIR . '/news/file/' . date ( "Y", $addtime ) )) {
			$dirimg = date ( "Y", $addtime ) . "/";
		}
		// Get link tags
		$bodytext = $row_news['content_vn'];
		if( preg_match_all( "/\<a[^\>]*href=\"([^\"]+)\"[^\>]*\>(.*)\<\/a\>/isU", $bodytext, $match ) )
		{
			foreach( $match[0] as $key => $_m )
			{
				if( preg_match_all( "/^javascript\:openform([^\/3cms](.*),'','','0')/", $match[1][$key], $link )) {
					$link[2][0] = str_replace("'", "", $link[2][0] );
					$arr_file = explode ( '/', $link[2][0] );
					$file_basename = $arr_file[sizeof($arr_file) - 1];
					$file_src = $domain_site . $link[2][0];
					$directory = NV_UPLOADS_REAL_DIR . "/news/file/".$dirimg;
					$url = rawurldecode($file_src);

					$upload = new NukeViet\Files\Upload($global_config['file_allowed_ext'], $global_config['forbid_extensions'], $global_config['forbid_mimes'],NV_UPLOAD_MAX_FILESIZE, NV_MAX_WIDTH, NV_MAX_HEIGHT);
					$upload->setLanguage($lang_global);
					$upload_info = $upload ->save_urlfile($url, $directory, false);
					if (empty($upload_info['error'])) {
						print_r('OK FILE---------------:'.$url.'<br/>');
						$nv_pathinfo_filename = nv_pathinfo_filename($upload_info['name']);
						$bodytext = str_replace ( $link[0][0].')', '/uploads/' . $module_data . '/file/'. $dirimg.$nv_pathinfo_filename.'.'.$upload_info['ext'], $bodytext );
					}
					else {
						print_r('LỖI FILE---------------:'.$url.'<br/>');
					}
				}
				else if( preg_match_all( "/^\/3cms(.*)/", $match[1][$key], $link )) {
					$link[0][0] = str_replace("'", "", $link[0][0] );
					$arr_file = explode ( '/', $link[0][0] );
					$file_basename = $arr_file[sizeof($arr_file) - 1];
					$file_src = $domain_site . $link[0][0];
					$directory = NV_UPLOADS_REAL_DIR . "/news/file/".$dirimg;
					$url = rawurldecode($file_src);

					$upload = new NukeViet\Files\Upload($global_config['file_allowed_ext'], $global_config['forbid_extensions'], $global_config['forbid_mimes'],NV_UPLOAD_MAX_FILESIZE, NV_MAX_WIDTH, NV_MAX_HEIGHT);
					$upload->setLanguage($lang_global);
					$upload_info = $upload ->save_urlfile($url, $directory, false);
					if (empty($upload_info['error'])) {
						print_r('OK FILE---------------:'.$link[0][0].'<br/>');
						$nv_pathinfo_filename = nv_pathinfo_filename($upload_info['name']);
						$bodytext = str_replace ( $link[0][0], '/uploads/' . $module_data . '/file/'. $dirimg.$nv_pathinfo_filename.'.'.$upload_info['ext'], $bodytext );
					}
					else {
						print_r('LỖI FILE---------------:'.$url.'<br/>');print_r('<br/>');
					}
				}


			}
		}

		    $bodyhtml = $bodytext;
			$bodyhtml = nv_nl2br ( $bodyhtml );
			$bodyhtml = strip_tags ( $bodyhtml,'<a><img>' );
			//$bodyhtml = nv_get_plaintext($bodyhtml, 1, 1);

		$publtime = (empty ( $startdatetime )) ? $createdatetime : $startdatetime;
		$sql = 'INSERT INTO ' . $lang_fix . '_' . $module_data . '_rows
				(catid, listcatid, topicid, admin_id, author, sourceid, addtime, edittime, status, publtime, exptime, archive, title, alias, hometext, homeimgfile, homeimgalt, homeimgthumb, inhome, allowed_comm, allowed_rating, hitstotal, hitscm, total_rating, click_rating) VALUES
				 (
				 ' . intval ( $catid ) . ',
				 :listcatid,
				 0,
				 0,
				 :author,
				 0,
				 ' . intval ( $addtime ) . ',
				 ' . intval ( $modifitime ) . ',
				 1,
				 ' . intval ( $publtime ) . ',
				 ' . intval ( $enddatetime ) . ',
				 1,
				 :title,
				 :alias,
				 :hometext,
				 :homeimgfile,
				 :homeimgalt,
				 :homeimgthumb,
				 1,
				 ' . $allowed_comm . ',
				 ' . intval ( $allowed_rating ) . ',
				 ' . intval ( $hitstotal ) . ',
				 ' . intval ( $hitscm ) . ',
				 ' . intval ( $total_rating ) . ',
				 ' . intval ( $click_rating ) . ')';

		$homeimgalt = '';
		$sourcetext = '';
		$hometext = nv_get_plaintext ( $hometext );
		$data_insert = array ();
		$data_insert ['listcatid'] = implode ( ',', $catids );
		$data_insert ['author'] = $arr_time ['name_writer'];
		$data_insert ['title'] = $row_news ['title_vn'];

		$data_insert ['alias'] = change_alias ( $row_news ['title_vn'] );
		$data_insert ['hometext'] = $hometext;
		$data_insert ['homeimgfile'] = $homeimgfile;
		$data_insert ['homeimgalt'] = $homeimgalt;
		$data_insert ['homeimgthumb'] = $homeimgthumb;
		try {
			$id = $db->insert_id ( $sql, 'id', $data_insert );
			if ($id > 0) {
				// insert detail
				$stmt = $db->prepare ( 'INSERT INTO ' . $lang_fix . '_' . $module_data . '_detail (`id`, `titlesite`, `description`, `bodyhtml`, `sourcetext`, `imgposition`, `copyright`, `allowed_send`, `allowed_print`, `allowed_save`, `gid`) VALUES
					(' . $id . ',
					' . $db->quote ( $row_news ['title_vn'] ) . ',
					 ' . $db->quote ( $hometext ) . ',
					 ' . $db->quote ( $bodyhtml ) . ',
					 ' . $db->quote ( $sourcetext ) . ',
					 1,
					 1,
					 1,
					 1,
					 1,
					 0
					 )' );
				$stmt->execute ();
				foreach ( $catids as $catid ) {
					$ct_query [] = ( int ) $db->exec ( 'INSERT INTO ' . $lang_fix . '_' . $module_data . '_' . $catid . ' SELECT * FROM ' . $lang_fix . '_' . $module_data . '_rows WHERE id=' . $id );
				}
				$id_check = $row_news ['articleid'];
				if (array_sum ( $ct_query ) != sizeof ( $ct_query )) {
					echo '<b>ERROR: ' . $row_news ['title_vn'] . '</b><br>';
				} else {
					echo $row_news ['title_vn'] . '<br>';
				}
				unset ( $ct_query );
			} else {
				echo '<b>ERROR: ' . $row_news ['title_vn'] . '</b><br>';
			}
		} catch ( PDOException $e ) {
			die ( $e->getMessage () );
		}
	}
	if($id_check > 0) {
		echo'xong';
		//echo('<meta http-equiv="refresh" content="0;url=/sqltomysqlBP.php?id='.$id_check.'">');
	}
	else {
		echo '<b>ERROR: ' . $id_check . '</b><br>';
	}

}

/*Thêm cat*/
function addCat($idsite) {
	global $db, $lang_fix, $module_data, $db2;
	$viewcat = 'viewcat_page_new';
	$weight = 0;
	$admin_id = 0;
	$_sql = 'SELECT catalogueid, name_vn, parentcatalogueid, imagename,link, organizationid FROM catalogue WHERE organizationid = ' . $db2->quote ( $idsite ) . ' AND catalogueid IN (SELECT catalogueid FROM article_catalogue)';
	$_query = $db2->query ( $_sql );
	$i = 0;
	$arr_title = $arr_organ = array ();
	while ( $row = $_query->fetch () ) {
		$row ['parentcatalogueid'] = 0;
		$row ['description'] = $row ['catalogueid'];
		++ $weight;
		nv_create_table_cat ( $weight, $weight, $viewcat, $module_data, $row ['name_vn'], change_alias ( $row ['name_vn'] ), $admin_id, $row ['parentcatalogueid'], $row ['description'] );
	}
	print_r('<br/>'.'xong cat'.'<br/>');
}
function nv_create_table_news($lang, $module_data, $newcatid) {
	global $db, $lang_fix, $module_data;
	$db->query ( "CREATE TABLE " . $lang_fix . "_" . $module_data . "_" . $newcatid . "(
	 id int(11) unsigned NOT NULL auto_increment,
	 catid smallint(5) unsigned NOT NULL default '0',
	 listcatid varchar(255) NOT NULL default '',
	 topicid smallint(5) unsigned NOT NULL default '0',
	 admin_id mediumint(8) unsigned NOT NULL default '0',
	 author varchar(250) default '',
	 sourceid mediumint(8) NOT NULL default '0',
	 addtime int(11) unsigned NOT NULL default '0',
	 edittime int(11) unsigned NOT NULL default '0',
	 status tinyint(4) NOT NULL default '1',
     weight int(11) NOT NULL default '0',
	 publtime int(11) unsigned NOT NULL default '0',
	 exptime int(11) unsigned NOT NULL default '0',
	 archive tinyint(1) unsigned NOT NULL default '0',
	 title varchar(250) NOT NULL default '',
	 alias varchar(250) NOT NULL default '',
	 hometext text NOT NULL,
	 homeimgfile varchar(255) default '',
	 homeimgalt varchar(255) default '',
	 homeimgthumb tinyint(4) NOT NULL default '0',
	 inhome tinyint(1) unsigned NOT NULL default '0',
	 allowed_comm varchar(255) default '',
	 allowed_rating tinyint(1) unsigned NOT NULL default '0',
     external_link tinyint(1) unsigned NOT NULL default '0',
	 hitstotal mediumint(8) unsigned NOT NULL default '0',
	 hitscm mediumint(8) unsigned NOT NULL default '0',
	 total_rating int(11) NOT NULL default '0',
	 click_rating int(11) NOT NULL default '0',
	 instant_active tinyint(1) NOT NULL default '0',
     instant_template varchar(100) NOT NULL default '',
	 instant_creatauto tinyint(1) NOT NULL default '0',
	 PRIMARY KEY (id),
	 KEY catid (catid),
	 KEY topicid (topicid),
	 KEY admin_id (admin_id),
	 KEY author (author),
	 KEY title (title),
	 KEY addtime (addtime),
	 KEY edittime (edittime),
	 KEY publtime (publtime),
	 KEY exptime (exptime),
	 KEY status (status),
	 KEY instant_active (instant_active),
	 KEY instant_creatauto (instant_creatauto)
	) ENGINE=MyISAM" );
}
function nv_create_table_cat($term_id, $weight, $viewcat, $module_data, $name, $slug, $admin_id, $parent = 0, $description = '') {
	global $db, $lang_fix;
	$sql = "INSERT INTO " . $lang_fix . "_" . $module_data . "_cat (catid, parentid, title, titlesite, alias, description, image, viewdescription, weight, sort, lev, viewcat, numsubcat, subcatid, inhome, numlinks, newday, keywords, admins, add_time, edit_time, groups_view) VALUES
			(" . $term_id . ", :parentid, :title, :titlesite, :alias, :description, '', '', :weight, '0', '0', :viewcat, '0', :subcatid, '1', '3', '2', :keywords, :admins, " . NV_CURRENTTIME . ", " . NV_CURRENTTIME . ", :groups_view)";

	$data_insert = array ();
	$data_insert ['parentid'] = $parent;
	$data_insert ['title'] = $name;
	$data_insert ['titlesite'] = $name;
	$data_insert ['alias'] = $slug . '-' . $term_id;
	$data_insert ['description'] = $description;
	$data_insert ['weight'] = $weight;
	$data_insert ['viewcat'] = $viewcat;
	$data_insert ['subcatid'] = '';
	$data_insert ['keywords'] = '';
	$data_insert ['admins'] = '';
	$data_insert ['groups_view'] = '6';
	$newcatid = 0;

	$newcatid = $db->insert_id ( $sql, 'catid', $data_insert );

	if ($newcatid > 0) {
		try {
			nv_create_table_news ( NV_LANG_DATA, $module_data, $newcatid );
		} catch ( PDOException $e ) {
			die ( $e->getMessage () );
		}

		if (!defined('NV_IS_ADMIN_MODULE')) {
		$db->query('INSERT INTO ' . $lang_fix . '_' . $module_data . '_admins (userid, catid, admin, add_content, pub_content, edit_content, del_content) VALUES (' . $admin_id . ', ' . $newcatid . ', 1, 1, 1, 1, 1)');
		}
	} else {
		$error .= '<br>Error: ' . $data_insert ['title'];
		print_r ( $data_insert );
		echo '<br/>' . $sql;
		die ( $error );
	}
}

function nv_get_plaintext($string, $keep_image = false, $keep_link = false) {
	// Get image tags
	if ($keep_image) {
		if (preg_match_all ( "/\<img[^\>]*src=\"([^\"]*)\"[^\>]*\>/is", $string, $match )) {
			foreach ( $match [0] as $key => $_m ) {
				$textimg = '';
				if (strpos ( $match [1] [$key], 'data:image/png;base64' ) === false) {
					$textimg = " " . $match [1] [$key];
				}
				if (preg_match_all ( "/\<img[^\>]*alt=\"([^\"]+)\"[^\>]*\>/is", $_m, $m_alt )) {
					$textimg .= " " . $m_alt [1] [0];
				}
				$string = str_replace ( $_m, $textimg, $string );
			}
		}
	}

	// Get link tags
	if ($keep_link) {
		if (preg_match_all ( "/\<a[^\>]*href=\"([^\"]+)\"[^\>]*\>(.*)\<\/a\>/isU", $string, $match )) {
			foreach ( $match [0] as $key => $_m ) {
				$string = str_replace ( $_m, $match [1] [$key] . " " . $match [2] [$key], $string );
			}
		}
	}

	$string = str_replace ( ' ', ' ', strip_tags ( $string ) );
	return preg_replace ( '/[ ]+/', ' ', $string );
}

/*Đổi tên*/
function string_to_filename($word) {
	if (defined ( 'NV_LANG_DATA' ) and file_exists ( NV_ROOTDIR . '/includes/utf8/lookup_' . NV_LANG_DATA . '.php' )) {
		include NV_ROOTDIR . '/includes/utf8/lookup_' . NV_LANG_DATA . '.php';
		$word = strtr ( $word, $utf8_lookup_lang );
	}

	if (file_exists ( NV_ROOTDIR . '/includes/utf8/lookup.php' )) {
		$utf8_lookup = false;
		include NV_ROOTDIR . '/includes/utf8/lookup.php';
		$word = strtr ( $word, $utf8_lookup ['romanize'] );
	}

	$word = rawurldecode ( $word );
	$word = preg_replace ( '/[^a-z0-9\.\-\_ ]/i', '', $word );
	$word = preg_replace ( '/^\W+|\W+$/', '', $word );
	$word = preg_replace ( '/[ ]+/', '-', $word );
	return strtolower ( preg_replace ( '/\W-/', '', $word ) );
}