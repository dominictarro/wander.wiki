# Wandbox
**Wander** operates around the **`Wandbox`** class.
This class contains methods for accessing all of Wandbox's API endpoints. It can initialize a class session, or it can be used to create a unique session belonging to an instance.
```py
import asyncio
from wander import Wandbox

async def main():
    # Initialize the session as a class variable
    await Wandbox.connect()

    # Initialize a session unique to an instance
    # Assumes an asynchronous event loop is already active
    wb = Wandbox()

    # Create a second unique session, independent of the class and other instance
    wb_2 = Wandbox()

    await Wandbox.close()
    await wb.close()
    await wb_2.close()
 
asyncio.run(main())
```

## **`Wandbox`** class variables
`Wanbox.session`
- `ClientSession` instance from `aiohttp`. Assumes session has been initialized as a class variable.

`Wandbox.url`
- Root url for the Wandbox API `https://wandbox.org/api/`.

## **`Wandbox`** GET methods
```py
import asyncio
from wander import Wandbox

async def main():
    await Wandbox.connect()

    # Get a list of all Wandbox compilers
    compilers = await Wandbox.fetch_list()

    # Get compiled results from some permanent link
    link_result = await Wandbox.get_permlink(link="a_link_assigned_by_wandbox") 

    # Get a basic code template for a given compiler
    template = await Wandbox.get_template(name="gcc")

    # Get a user's activity status (online/offline) and GitHub username given the active session
    user = await Wandbox.get_user(session="a_session_id")
```

## **`Wandbox`** POST methods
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
    permlink_2 = await Wandbox.permlink(code=gcc_code, compiler=gcc, stdin=100)

asyncio.run(main())
```
