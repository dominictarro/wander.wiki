# Wandbox
**Wander** operates around the **`Wandbox`** class.
This class contains methods for accessing all of Wandbox's API endpoints.

## GET methods
```py
import asyncio
from wander import Wandbox

async def main():
    await Wandbox.connect()

    # Get a list of all Wandbox compilers
    compilers = await Wandbox.compilers()

    # Get compiled results from some permanent link
    link_result = await Wandbox.get_permlink(link="a_link_assigned_by_wandbox") 

    # Get a basic code template for a given compiler
    template = await Wandbox.get_template(name="gcc")

    # Get a user's activity status (online/offline) and GitHub username given the active session
    user = await Wandbox.get_user(session="a_session_id")

asyncio.run(main())
```

## POST methods
```py
import asyncio
from wander import Wandbox

# Demo Python code
cpy = "cpython-3.8.0"
cpy_code = """print('Hello, World!')"""

# Demo C++ code
gcc = "gcc-10.1.0-c"
gcc_code = """
#include <iostream>
using namespace std;

int main() {
    int user_num;
    cin >> user_num;
    cout << "Was given number: " << user_num << endl;
    return 0;
}"""

async def main():
    await Wandbox.connect()

    # Post code to be compiled
    results = await Wandbox.compile(code=cpy_code, compiler=cpy)
    
    # Post code to be compiled and receive compiler results in `ndjson` form.
    results_nd = await Wandbox.compile_nd(code=cpy_code, compiler=cpy)

    # Post code to be compiled and receive a permanent link to access its results by
    permlink_1 = await Wandbox.compile(code=gcc_code, compiler=gcc, stdin=100, save=True)

    # Another means of posting code to be compiled and receiving a permanent link to access its results by
    permlink_2 = await Wandbox.post_permlink(code=gcc_code, compiler=gcc, stdin=100)

asyncio.run(main())
```

## Document Format
API results are returned in their primitive form. The model image demonstrates the functions and displays the structure of the API's results. Can also be viewed [here](https://github.com/melpon/wandbox/blob/master/kennel2/API.rst#get-permlinklink).


![](https://github.com/dominictarro/wander/blob/main/supp/model-doc.jpg)