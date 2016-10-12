## Base functions

**docker run**

```
./docker/run.sh -i image_name -c container_name -v from_dir1:to_dir1 -v from_dir2:to_dir2
```

will generate 

```
docker run 
    -d
    --name container_name
    -v from_dir1:to_dir1
    -v from_dir2:to_dir2
    image_name
```


