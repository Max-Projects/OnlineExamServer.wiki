```
class Response {
    public boolean success;

    public int errorCode;
    /*
     * 0: unknown state
     * 1: network error
     * 2: invalid username/password
     * 3: ...
     */

    public Map<String, Object> content;
}
```