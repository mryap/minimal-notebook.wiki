###  Save Docker images after installing python package

After running a Docker image with Panda(pd), matplotlib(plt) and seasborn(sns) installed, how do I retain them in Docker without running `pip install pandas matplotlib seaborn` everytime?


![](https://user-images.githubusercontent.com/15719191/50376298-1f38de80-0603-11e9-8282-f920dcdd7e4f.png)

### Solutions

1. Use `docker ps -l` to list all of the available containers
2. Next, use container id to commit the changes with a name `pd-plt-sns` so you don't need to remember the hexadecimal image number!
3. Run the `docker images` command to see the new image, `pd-plt-sns` listed.

### How to remove <none> images after building

`docker rmi $(docker images --filter “dangling=true” -q --no-trunc)`

#### References

https://www.linode.com/docs/applications/containers/create-tag-and-upload-your-own-docker-image/

https://stackoverflow.com/a/19586627/6087933

https://forums.docker.com/t/how-to-remove-none-images-after-building/7050/6