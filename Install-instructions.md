DISCLAIMER: The halogenOS software is provided "as is", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose and noninfringement. IN NO EVENT SHALL THE AUTHORS OR THE COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
You are responsible for what you do with your own device. With great freedom comes great responsibility.

Now to the installation instructions.

**Requirements:**
- 3.2 Firmware or newer (currently tested NOS3.2 2026-04-16)

**Instructions:**
1. Download the boot.img and vendor_boot.img provided in the release
1. Use fastboot or your preferred way to flash both of these. (`fastboot flash boot boot.img && fastboot flash vendor_boot vendor_boot.img`). If you already have a compatible recovery installed (most lineage-based recoveries should work), this step is not required, but recommended.
1. Reboot into recovery (do not change the slot before rebooting)
1. If this is your first time flashing halogenOS, it's **highly recommended** to wipe data (factory reset) in recovery now. Upgrading from 15.2 is supported. Tested upgrade path is 14 → 15 → 15.1 → 15.2 → 16.0 → 16.2
1. Apply update → Apply from ADB
1. Sideload the ZIP from the release (`adb sideload halogenOS_Spacewar-...`)