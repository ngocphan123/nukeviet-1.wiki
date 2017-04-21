``define('NV_ADMIN', true);``

//Xac dinh thu muc goc cua site <br/>
``define('NV_ROOTDIR', str_replace('\\', '/', realpath(pathinfo(__file__, PATHINFO_DIRNAME) . '/../')));``<br/>

``require NV_ROOTDIR .'/includes/mainfile.php';``

``$lang = NV_LANG_DATA;``
``$sql = 'SELECT * FROM ' . $db_config['prefix'] . '_' . NV_LANG_DATA . '_modules ORDER BY weight ASC';``
``$result = $db->query($sql);``
``$modules = $result->fetchAll();``<br/>

``foreach ($modules as $row) {``<br/>
    ``$module_name = $row['title'];``<br/>
    ``$module_file = $row['module_file'];``<br/>
    ``$module_data = $row['module_data'];``<br/>
    ``if ($module_file == 'news') {``<br/>
        ``$db->query("INSERT INTO " . NV_CONFIG_GLOBALTABLE . " (lang, module, config_name, config_value) VALUES ('" . $lang . "','" . $module_name . "','copy_news',0)");``<br/>
    ``}``<br/>
	``elseif ($module_file == 'page') {``<br/>
        ``$db->query("INSERT INTO " . NV_CONFIG_GLOBALTABLE . " (lang, module, config_name, config_value) VALUES ('" . $lang . "','" . $module_name . "','copy_page',0)");``<br/>
    ``}``<br/>
``}``<br/>
``}``<br/>