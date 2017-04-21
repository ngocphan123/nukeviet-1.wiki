`define('NV_ADMIN', true);`

`//Xac dinh thu muc goc cua site`
`define('NV_ROOTDIR', str_replace('\\', '/', realpath(pathinfo(__file__, PATHINFO_DIRNAME) . '/../')));`

`require NV_ROOTDIR .'/includes/mainfile.php';`

`$lang = NV_LANG_DATA;`
`$sql = 'SELECT * FROM ' . $db_config['prefix'] . '_' . NV_LANG_DATA . '_modules ORDER BY weight ASC';`
`$result = $db->query($sql);`
`$modules = $result->fetchAll();`

`foreach ($modules as $row) {`
    `$module_name = $row['title'];`
    `$module_file = $row['module_file'];`
    `$module_data = $row['module_data'];`
    `if ($module_file == 'news') {`
        `$db->query("INSERT INTO " . NV_CONFIG_GLOBALTABLE . " (lang, module, config_name, config_value) VALUES ('" . $lang . "','" . $module_name . "','copy_news',0)");`
    `}`
	`elseif ($module_file == 'page') {`
        `$db->query("INSERT INTO " . NV_CONFIG_GLOBALTABLE . " (lang, module, config_name, config_value) VALUES ('" . $lang . "','" . $module_name . "','copy_page',0)");`
    `}`
`}`