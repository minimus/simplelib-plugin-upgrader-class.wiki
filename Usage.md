Include this class into your plugin using “init” action.

`add_action( 'init', array( &$this, 'updatingService' ) );`

`init` action hundler:

	public function updatingService() {
		$settings = self::getSettings();
		include_once ('tools/simplelib-plugin-upgrader.php');
		$emToken = self::decryptData($settings['emToken']);
		$this->samProUpgrader = new SimpleLibPluginUpgrader('12721925', array(
				'token' => $emToken,
				'version' => SAM_PRO_VERSION,
				'slug' => 'sam-pro-lite',
				'pluginSlug' => basename( SAM_PRO_PATH ) . '/' . basename( SAM_PRO_MAIN_FILE ),
				'name' => 'SAM Pro Lite',
				'homepage' => 'http://uncle-sam.info/sam-pro-lite/sam-pro-lite-info/features/'
			),
			array( &$this, 'splitDescription' )
		);
	}

User defined function for split description to sections:

	public function getSections( $data = null ) {
		if ( is_null( $data ) || empty( $data ) ) {
			return array();
		}

		$out                = array();
		$sections           = explode( '<h2 id="item-description__changelog">Changelog</h2>', $data );
		$out['description'] = ( isset( $sections[0] ) ) ? $sections[0] : '';
		$out['changelog']   = ( isset( $sections[1] ) ) ? $sections[1] : '';

		return $out;
	}