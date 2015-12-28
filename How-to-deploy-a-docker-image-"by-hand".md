If the docker hub registry is down, we can still deploy an image by hand

1. Find which image do you want to deploy to production

```
docker ps
```

2. Tag the image if it is not tagged

```
docker tag <hash> <tag>
```

3. Dump image

```
docker save -o <file> <image>
```

4. Copy image to the other server

```
scp <file> <dest>
```

5. Load image

```
docker load -i <file>
```