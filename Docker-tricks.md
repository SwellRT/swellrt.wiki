# Create a data image

```sh
docker create --name demo-swellrt-data p2pvalue/swellrt
```

# Access to data volumes

```sh
docker run --volumes-from demo-swellrt-data -i -t ubuntu /bin/bash
```

# Run image

```sh
docker run --volumes-from demo-swellrt-data --name demo-swellrt -h demo-swellrt.p2pvalue.eu -p 127.0.0.1:9898:9898 -d p2pvalue/swellrt
```