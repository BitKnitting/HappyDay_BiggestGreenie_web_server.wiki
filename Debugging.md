Several debugging techniques are used:
* **Source code using [pdb](https://docs.python.org/3/library/pdb.html)**.  We put this line in the python app where we want to start line level debugging, eg:
```
@app.route('/getData', methods=['POST'])
def getData():
    import pdb;pdb.set_trace()
    plot_date = request.get_json()
    if (plot_date['dateUnit'] == 'DAY'):
```
Source code is useful prior to setting up as a stop/start service with systemd.
* **Logging** 