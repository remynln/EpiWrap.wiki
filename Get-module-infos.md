Now to get Modules infos you need to do like that:  

```python
profile = client.get_module("module name", "code")
```
You can use the module class like that

```python
module = client.get_module("B-MUL-100", "TLS-1-1")
print(str(module.credits))
```

```bash
$> python3 exemple.py
-> 5
```

where module name equals to *B-MUL-100* for example and code is like *TLS-1-1* check [this](https://github.com/Waz0x/EpiWrap/tree/master/api_explanation/module) if you are confused

```
scolaryear
codemodule
codeinstance
semester
scolaryear_template
title
begin
end_register
end
past
closed
opened
user_credits
credits
description
competence
flags
instance_flags
max_ins
instance_location
hidden
old_acl_backup
resp
assistant
rights
template_resp
allow_register
date_ins
student_registered
student_grade
student_credits
color
student_flags
current_resp
activites
```

You can reefer to a module for more infos `https://intra.epitech.eu/module/2020/B-MUL-100/TLS-1-1/?format=json` for example