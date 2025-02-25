```
// ACF group field checking if array keys have value
function acf_group_field_key_value_checking($arr){
	$arr_count = count($arr);
	$arr_key_values = false;

	foreach ($arr as $key => $value) {
		if(!empty($arr[$key])){
			$arr_key_values = true;
		}
	}

	return $arr_key_values;
}
```